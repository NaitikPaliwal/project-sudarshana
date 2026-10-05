# config/

Configuration files for SUDARSHANA.

## Purpose

- Application-level config (solver parameters, API settings, thresholds)
- Environment-specific overrides
- Constraint parameter templates (crew rest limits, duty caps, capacity)

## Notes

- Runtime secrets go in `.env` (never committed)
- Constraint parameters (crew rest, duty limits) are **parameterised and set by the operator**
- No config file should contain cloud endpoints — on-prem only
