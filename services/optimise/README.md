# services/optimise/

**Pipeline stage 3 — Anytime Repair Engine**

## Responsibility

- **Repair** the live ATO under disruption using Adaptive Large Neighbourhood Search (ALNS)
- **Warm-start** from the incumbent plan — never cold-start unless forced
- **Anytime property** — any interrupt still returns a legal plan (feasibility is a search invariant)

## Key properties

- Feasibility maintained at every iteration — interrupted search = valid plan
- Warm-start vs cold-start latency is a key metric (`[PENDING-BENCH]`, target < 5s)
- Performance profile to be measured per Zilberstein (1996) anytime algorithm requirements

## References

- Dean & Boddy (1988), Zilberstein (1996) — anytime algorithms
- Ouelhadj & Petrovic (2009) — dynamic scheduling / robust predictive-reactive
