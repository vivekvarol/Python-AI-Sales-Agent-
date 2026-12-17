# ADR-0003: Optional Redis Session Memory with In-Memory Fallback

## Status
Accepted

## Context
Each active call needs a persistent conversation history (`conversation_history`) across turns, and potentially across reconnects, without requiring heavy database migrations or blocking local development when a database service is not running.

## Decision Drivers
- Low-latency read/write access for per-call message lists keyed by `call_sid`
- Zero-friction local startup even when external state stores are unavailable

## Considered Options
- Optional Redis (`localhost:6379`) with a 1-hour TTL and in-memory fallback
- Mandatory relational database (e.g., PostgreSQL with an ORM)

## Decision
Optional Redis persistence (`conversation:{call_sid}` with a `3600`-second expiration) was chosen, falling back to an in-memory `conversation_history` list per WebSocket connection if Redis is unreachable at startup.

## Consequences
### Positive
- Automatic TTL cleanup (`setex(..., 3600, ...)`) prevents unbounded growth of call transcripts in Redis.
- Application starts and handles calls even without a running Redis instance.

### Negative / Trade-offs
- When Redis is unavailable, conversation state is lost if the WebSocket disconnects or the process restarts.
- Redis connection host and port (`localhost:6379`) are currently hardcoded in `main.py` rather than configured via environment variables.
