# services/board/

**Pipeline stage 5 — Tasking Board & Audit Log**

## Responsibility

- Render the **final plan** as a Gantt-style tasking board
- Generate a **narration panel** (briefing from the decision trace)
- Produce the **hash-chained audit record** of every plan, rejection, and binding constraint
- Provide the **inject button** for scenario testing

## Design notes

- Audit log uses SHA-256 hash chaining — tamper-evident and replayable
- Every plan entry records: timestamp, plan state, binding constraints, soft relaxations (if any)
- Output is consumed by the offline PWA (`ui/`)
