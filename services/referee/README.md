# services/referee/

**Pipeline stage 4 — Deterministic Constraint Gate** `[DETERMINISTIC]`

## Responsibility

- **Accept or reject** every plan — it does not negotiate or repair
- Enforce all **hard constraints** (machine-inviolable):
  - Crew rest & duty limits
  - Aircraft-type compatibility
  - Fuel constraints
  - Maintenance windows
  - Runway / turnaround capacity
  - Active threat volumes (delegates to `threat_router/`)
- Log every rejection with the **binding constraint** that caused it

## Design notes

- The Referee is **deterministic** — same input always produces same accept/reject
- Uses Google OR-Tools CP-SAT `INFEASIBLE` status as a cross-check proof
- "A hard constraint is never relaxed. The system never returns 'no plan'."
- Feasibility = 100% **by construction** (the only metric guaranteed before benchmarking)

## Why it exists

> Bengio, Lodi & Prouvost (2021) §6.1: "the learned algorithm does not give any guarantee
> in terms of optimality, but it is even more critical that **feasibility is not guaranteed
> either**… or if it even respects the constraints of the problem."

The Referee exists because ML alone cannot guarantee feasibility.
