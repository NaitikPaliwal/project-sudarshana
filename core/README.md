# core/

Shared domain types, constraints, and objective definition.

## Will contain

- **Domain types** — ATO, Sortie, Aircraft, Crew, ThreatVolume, etc.
- **Constraint definitions** — hard constraints (machine-inviolable) vs soft constraints (command-waivable)
- **Objective function** — `Σ priority × P(success) − α·churn − β·delay`
- **Decision variables** — assignment, sequencing, timing
- **Common utilities** — shared across all services

## Design notes

- Hard constraints are **never relaxed** — the Referee enforces this
- Soft constraints can be relaxed with logging — the audit trail records which and why
- All types should be serialisable for the hash-chained audit log
