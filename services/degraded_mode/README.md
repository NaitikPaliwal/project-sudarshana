# services/degraded_mode/

**X-Factor 3 — Degraded Command-Post Mode**

## Responsibility

- Produce **legal plans from partial data** when comms are degraded or data links are down
- Flag all degraded-mode plans as **PROVISIONAL**
- On reconnect: **propose an upgrade** (re-validated against the new state) — the operator confirms

## Design notes

- Grayed-out data sources + uncertainty bands indicate what's missing
- PROVISIONAL flag is machine-set; human confirmation required on reconnect
- Auto-upgrade on reconnect was identified as an **injection path** by red team —
  mitigation: re-validate against the new state, not just apply the old plan

## Heritage

- Offline-first philosophy from **PolarNav AI** (SIH26059) edge deployment
