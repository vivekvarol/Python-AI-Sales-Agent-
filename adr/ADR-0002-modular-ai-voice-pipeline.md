# ADR-0002: Modular STT, LLM, and Streaming TTS Pipeline

## Status
Accepted

## Context
Building a voice sales agent requires converting caller audio to text, reasoning over conversation state with structured tool execution (`book_demo`, `transfer_to_human`), and returning natural-sounding speech compatible with Twilio's 8kHz μ-law telephony format.

## Decision Drivers
- Flexibility to independently choose best-in-class models for speech recognition, reasoning, and voice synthesis
- Direct compatibility with Twilio's `ulaw_8000` audio stream format to avoid extra transcoding

## Considered Options
- Modular pipeline: OpenAI Whisper (`whisper-1`) + OpenAI Chat (`gpt-4o-mini`) + ElevenLabs (`eleven_flash_v2_5`)
- Single-vendor end-to-end speech-to-speech API

## Decision
A modular three-stage pipeline was chosen: buffered audio is transcribed via OpenAI `whisper-1`, processed by `gpt-4o-mini` with function calling, and synthesized via ElevenLabs `eleven_flash_v2_5` with `output_format="ulaw_8000"`.

## Consequences
### Positive
- ElevenLabs outputs `ulaw_8000` directly, allowing chunks to be base64-encoded and forwarded to Twilio without audio transcoding.
- Explicit text transcript enables deterministic keyword-based call transfer checks alongside LLM tool calling.

### Negative / Trade-offs
- Sequential buffering (32,000 bytes / ~2 seconds of audio) and temporary `.wav` file I/O introduce turn-taking latency compared to streaming STT.
- Managing three separate external API integrations increases vendor surface area.
