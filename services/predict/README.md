# services/predict/

**Pipeline stage 2 — Disruption Prediction** `[ML]`

## Responsibility

- Predict **what breaks next** — which aircraft, crew, or resource is likely to become unavailable
- Predict **which repair holds** — which rescheduling actions are likely to remain stable

## Approach

- **LSTM sequence model** (PyTorch)
- Trained on synthetic scenario data (seeded generator — no historical logs exist, stated openly)
- CP-SAT solved to optimality on small instances serves as both exact baseline and teacher

## Heritage

- LSTM architecture reused from **PolarNav AI** (SIH26059) drift prediction module
