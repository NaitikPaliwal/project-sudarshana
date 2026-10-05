# api/

FastAPI application — the HTTP interface to the SUDARSHANA pipeline.

## Will contain

- API routes for plan submission, disruption injection, and plan retrieval
- WebSocket endpoint for real-time tasking board updates
- Schema validation (Pydantic models)
- Health check endpoint

## Design notes

- **On-premises only** — no external API calls at runtime
- Human-on-the-loop: the API proposes plans; command authority stays with the operator
