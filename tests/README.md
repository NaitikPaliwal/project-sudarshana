# tests/

Test suite for SUDARSHANA.

## Structure

```
tests/
├── unit/          # per-service unit tests
├── integration/   # cross-service pipeline tests
└── scenarios/     # named scenario injects (the three falsifiable scenarios)
```

## Testing philosophy

- **Feasibility is tested by construction** — the Referee rejects infeasible plans;
  cross-check against CP-SAT `INFEASIBLE` proof
- **Scenarios are named and falsifiable** — not generic "it works" tests
- **Honesty rule applies to tests** — no fabricated benchmark numbers

## Running tests

```bash
# When implemented:
pytest tests/unit/
pytest tests/integration/
pytest tests/scenarios/
```
