# services/threat_router/

**X-Factor 2 — Threat-Aware Safe-Corridor Routing**

## Responsibility

- Given a set of **active threat rings** (SAM envelopes, restricted zones), compute a
  **safe corridor** that avoids all threat volumes
- Uses **modified A*** to return a corridor, not a refusal
- Called by the Referee to check: feasible ≠ survivable

## Design notes

- "A plan can obey every crew and fuel rule and still fly through a live SAM envelope"
- Safety margin is configurable (`THREAT_SAFETY_MARGIN_KM` in `.env`)
- Geometry assertion: if the corridor comes within margin of a ring, the system rejects
  rather than publishing a plan that contradicts itself

## Heritage

- Modified A* reused from **PolarNav AI** (SIH26059) ice-aware pathfinding module

## References

- Zabarankin, Uryasev & Pardalos (2002) — minimum-risk routing under radar/SAM detection
  as a Constrained Shortest Path Problem
