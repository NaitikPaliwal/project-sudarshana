# Security Policy — Project SUDARSHANA

## Scope

SUDARSHANA is designed for **on-premises deployment** in defence environments. Security is a
first-class constraint, not an afterthought.

## Supported Versions

| Version | Supported |
|---------|-----------|
| dev (current) | ✅ |

## Reporting a Vulnerability

If you discover a security vulnerability, please report it **privately**.

**Do NOT open a public GitHub issue for security vulnerabilities.**

Contact: *(team email to be added)*

### What to include

- Description of the vulnerability
- Steps to reproduce
- Potential impact
- Suggested fix (if any)

### Response timeline

- **Acknowledgement:** within 48 hours
- **Assessment:** within 1 week
- **Fix (if confirmed):** as soon as possible

## Security Design Principles

1. **No cloud at runtime** — all processing stays on-premises
2. **Hash-chained audit log** — tamper-evident record of every plan and decision
3. **Deterministic referee** — constraint checks are not learned; they cannot be fooled
4. **Input validation** — all ingested data (ATO, serviceability, threat) is schema-validated
5. **Degraded-mode safety** — PROVISIONAL flags are machine-set and require human confirmation
   on reconnect; auto-upgrade was identified as an injection path (red team) and requires
   re-validation against the new state
6. **No LLM in the decision path** — narration is template-rendered from the decision trace;
   it cannot hallucinate or contradict the plan
