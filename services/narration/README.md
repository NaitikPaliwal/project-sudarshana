# services/narration/

**X-Factor 5 — Explainable Narration**

## Responsibility

- Render **deterministic template briefings** from the decision trace
- Every decision names the **constraint that bound** — the briefing is auditable
- No LLM — the narration cannot hallucinate or contradict the plan

## Design notes

- "Given an audience, an explainable AI…" (Arrieta et al. 2020) — our audience is a duty
  officer, so the artefact is a briefing
- Templates are static text with slot-fills from the decision trace
- Output is displayed in the narration panel of the tasking board
