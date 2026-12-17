# ADR-0001: FastAPI and WebSockets for Real-Time Voice Streaming

## Status
Accepted

## Context
The AI Sales Agent must receive Twilio voice webhook requests and maintain a full-duplex, real-time audio stream for each active phone call. Traditional synchronous HTTP frameworks cannot cleanly handle concurrent bidirectional WebSocket streams alongside async external API calls without blocking.

## Decision Drivers
- Native `async`/`await` support for concurrent I/O across Twilio, OpenAI, and ElevenLabs
- Built-in WebSocket support in the same application process as the HTTP webhook

## Considered Options
- FastAPI with Uvicorn ASGI server
- Flask with a separate WebSocket extension or worker pool

## Decision
FastAPI running on Uvicorn was chosen to serve both the `POST /incoming-call` TwiML webhook and the `WS /media-stream` WebSocket endpoint in a single-process async application (`main.py`).

## Consequences
### Positive
- Single-file, low-overhead setup with native async WebSocket handling (`twilio_ws.iter_text()`).
- Seamless integration with async SDKs (`AsyncOpenAI`, `AsyncElevenLabs`).

### Negative / Trade-offs
- No built-in Twilio request signature verification is currently configured on `/incoming-call` or `/media-stream`.
- Long-running WebSocket connections tie up a single Uvicorn process unless scaled behind a multi-worker or load-balanced deployment.
