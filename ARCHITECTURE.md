# Architecture — PGAI Patient Voice Bot

## Overview

This system makes automated outbound phone calls to the Pretty Good AI test
line and conducts realistic patient conversations using an LLM-driven persona.
It records both sides of each conversation and produces transcripts for bug
analysis.

## How It Works

When make_calls.py triggers a call, Twilio places an outbound PSTN call to
the PGAI test line. Once the call connects, Twilio opens a bidirectional audio
stream to our FastAPI WebSocket server. Inbound audio from the PGAI agent
arrives as G.711 ulaw chunks at 8kHz. The server buffers these chunks and
measures their loudness (RMS) to detect when the agent has finished speaking,
which it treats as about 1 second of silence after speech.

The buffered audio is then converted to WAV and transcribed by Groq Whisper
(whisper-large-v3-turbo). The transcript goes to Groq's Llama 3.1 8B Instant
model, which responds as the patient persona defined in scenarios.py. The
patient response text goes to Deepgram TTS, which returns linear16 PCM audio.
We convert that to ulaw using Python's stdlib audioop module and stream it back
to Twilio so the PGAI agent hears the patient.

## Key Design Decisions

Transcription and the patient LLM both run on Groq, so one API key and one
client cover both steps. Turn detection is done locally with a simple RMS
silence check, so audio is only sent for transcription once the agent has
finished a full utterance. Audio that arrives while the patient is speaking is
ignored, which stops the bot from responding in the middle of its own turn.

Deepgram is used only for text-to-speech. Its output is requested as linear16
at 8kHz, so the conversion to ulaw is a single stdlib call with no ffmpeg or
pydub dependency. This keeps the setup simple and cross-platform. All
conversation history is maintained across turns so the patient remembers
context from earlier in the call.

audioop was removed from the standard library in Python 3.13, so requirements.txt
installs the audioop-lts package as a drop-in replacement on 3.13 and newer.
