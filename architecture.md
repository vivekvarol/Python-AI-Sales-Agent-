# System Architecture

This document describes the architecture, component responsibilities, and runtime data flows of the **AI Sales Agent** application (`main.py`).

## Architecture Diagram

```mermaid
flowchart TD
    Caller["Caller (Phone / PSTN)"] -->|1. Inbound Voice Call| Twilio["Twilio Voice & Media Streams"]
    Twilio -->|2. POST /incoming-call| FastAPI["FastAPI Backend (main.py)"]
    FastAPI -->|3. TwiML Connect Stream| Twilio
    Twilio <-->|4. WS /media-stream (base64 ulaw_8000)| FastAPI

    FastAPI -->|5. Buffered Audio (temp WAV)| Whisper["OpenAI Whisper (whisper-1)"]
    Whisper -->|6. Transcript Text| FastAPI

    FastAPI -->|7. Conversation History + Tools| GPT["OpenAI Chat (gpt-4o-mini)"]
    GPT -->|8. Reply Text or Tool Call| FastAPI

    FastAPI -->|9. Reply Text| ElevenLabs["ElevenLabs TTS (eleven_flash_v2_5)"]
    ElevenLabs -->|10. ulaw_8000 Audio Chunks| FastAPI

    FastAPI <-->|Load / Save conversation:call_sid| Redis["Redis (localhost:6379, Optional)"]
    FastAPI -->|Call Update TwiML Dial| Twilio
    Twilio -->|Bridge Call| Human["Human Sales Representative"]
```

> **Note:** There is no separate frontend web application or relational database in this repository. All call orchestration runs inside the FastAPI service.

## Component Responsibilities

- **Caller (Phone / PSTN):** Initiates an inbound voice call to the provisioned Twilio phone number and interacts via speech.
- **Twilio Voice & Media Streams:** Terminates the PSTN call, invokes the `/incoming-call` webhook for routing instructions, streams bidirectional 8kHz μ-law audio over `/media-stream`, and executes live call transfers via the Twilio REST API.
- **FastAPI Backend (`main.py`):** Hosts the HTTP webhook and WebSocket server, buffers incoming audio chunks, enforces keyword-based and tool-based transfer rules, orchestrates AI API calls, and streams synthesized audio back to Twilio.
- **OpenAI Whisper (`whisper-1`):** Transcribes buffered caller audio segments into text.
- **OpenAI Chat (`gpt-4o-mini`):** Generates concise, persona-driven sales responses and decides when to invoke the `book_demo` or `transfer_to_human` tools.
- **ElevenLabs TTS (`eleven_flash_v2_5`):** Converts the assistant's text responses into streaming `ulaw_8000` audio chunks ready for Twilio playback.
- **Redis (`localhost:6379`, Optional):** Stores per-call conversation history under `conversation:{call_sid}` with a 3600-second (1-hour) TTL; if unavailable at startup, the backend falls back to in-memory storage for the active WebSocket session.
- **Human Sales Representative:** Receives live transferred calls when Twilio executes `<Dial>` to `HUMAN_AGENT_NUMBER`.

## Data Flow

### 1. Inbound Call & Conversational Turn

1. A caller dials the Twilio phone number. Twilio sends an HTTP `POST` request to `/incoming-call`.
2. FastAPI returns TwiML XML containing `<Connect><Stream url="wss://{host}/media-stream" /></Connect>`.
3. Twilio opens a WebSocket connection to `/media-stream` and sends a `start` event with `streamSid` and `callSid`.
4. FastAPI initializes `conversation_history` (loading from Redis key `conversation:{call_sid}` if Redis is available) and sends a welcome greeting via ElevenLabs TTS (`send_audio_response`).
5. As the caller speaks, Twilio sends `media` events containing base64-encoded audio payloads. FastAPI decodes and appends bytes to `audio_buffer`.
6. Once `audio_buffer` reaches at least `32000` bytes (~2 seconds at 8kHz), FastAPI writes a temporary file (`temp_{call_sid}.wav`), sends it to OpenAI Whisper (`whisper-1`), deletes the temporary file, and appends the transcribed text to `conversation_history`.
7. FastAPI sends `conversation_history` and tool definitions (`book_demo`, `transfer_to_human`) to `gpt-4o-mini`.
8. If `book_demo` is called, `book_demo_in_crm` (currently a stub/placeholder for CRM/calendar integration) returns a confirmation message, which is spoken back to the caller. Otherwise, the assistant's text reply is spoken via ElevenLabs (`eleven_flash_v2_5`, `ulaw_8000`) and streamed back to Twilio as `media` events followed by a `mark` event (`response_complete`).
9. Conversation history is saved to Redis with a 1-hour expiration (if Redis is connected). When Twilio sends a `stop` event, the final state is persisted and the WebSocket loop exits.

### 2. Escalation / Live Call Transfer

1. Transfer is triggered either when the caller's transcript contains a transfer phrase (e.g., `"speak to a human"`, `"transfer me"`) or when `gpt-4o-mini` invokes the `transfer_to_human` tool.
2. FastAPI streams a brief hold message to the caller via ElevenLabs TTS.
3. FastAPI calls `twilio_client.calls(call_sid).update(...)` with TwiML `<Response><Dial>{HUMAN_AGENT_NUMBER}</Dial></Response>`, bridging the caller to the human representative.

## Deployment Topology

No `Dockerfile`, `docker-compose.yml`, or CI/CD configuration exists in this repository. The application is currently structured for single-process execution via `uvicorn` (`python main.py`, default port `5050`), with an optional local Redis instance on `localhost:6379` and a public HTTPS/WSS tunnel (such as `ngrok`) for Twilio webhook and Media Stream delivery during development.
