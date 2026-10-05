# services/cascade/

**X-Factor 1 — Cascade Containment**

## Responsibility

- Model disruptions as a **dependency graph** — one unserviceable tail is never one cancelled
  sortie; it's a cascade
- **Cut the blast at its root** — repair at the root so briefs outside the boundary never change
- Keep **schedule churn low** by containing the disruption radius

## Design notes

- Uses NetworkX for dependency graph representation
- "Coupled networks fail abruptly" (Buldyrev et al. 2010) — cited for the regime, never
  quantitatively
- Two-panel visualisation: before/after cut (danger pulse 2–3 hops, accent cut edge)
