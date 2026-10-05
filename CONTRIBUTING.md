# Contributing to SUDARSHANA

Thank you for your interest in contributing to Project SUDARSHANA.

## Development Setup

1. Clone the repository
2. Copy `.env.example` → `.env` and fill in local config
3. Create a virtual environment: `python -m venv .venv`
4. Activate it and install dependencies (when `requirements.txt` is available)
5. Run tests: `pytest tests/`

## Code Style

- Python: follow PEP 8
- Type hints are required on all public functions
- Docstrings on all modules, classes, and public functions

## Branch Naming

- `feat/<description>` — new features
- `fix/<description>` — bug fixes
- `docs/<description>` — documentation only
- `refactor/<description>` — code restructuring

## Commit Messages

Use conventional commits:
```
feat(referee): add fuel constraint check
fix(optimise): warm-start crash on empty plan
docs(readme): update setup instructions
```

## Pull Request Checklist

- [ ] Tests pass (`pytest tests/`)
- [ ] No unmeasured number appears as a result (honesty rule)
- [ ] No cloud dependency introduced (MoD compliance)
- [ ] Linting passes
- [ ] README updated if directory structure changed

## Architecture Constraints

> These are non-negotiable — they come from the project doctrine.

1. **AI proposes, rules dispose** — the Referee is deterministic; ML never decides alone
2. **Never no-plan** — the fallback hierarchy must always produce at least one legal plan
3. **On-premises only** — no cloud calls at runtime
4. **No proprietary solver dependency** — stick to Apache-2.0 licensed tools
5. **Audit trail** — every plan, rejection, and binding constraint is hash-chain logged

## Security

See [SECURITY.md](./SECURITY.md) for vulnerability disclosure.
