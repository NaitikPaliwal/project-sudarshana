# services/ingest/

**Pipeline stage 1 — Data Ingestion**

## Responsibility

Ingest and validate all inputs required for planning:

- **ATO** (Air Tasking Order) — the current plan
- **Serviceability data** — aircraft availability and maintenance status
- **Crew status** — duty hours, rest state, qualifications
- **Threat data** — active threat rings, SAM envelopes, restricted zones

## Design notes

- All input is **schema-validated** before passing downstream
- Supports partial data ingestion for degraded-mode operation (X3)
- Timestamps all ingested data for audit trail
