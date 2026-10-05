# ui/

Offline PWA — the Tasking Board frontend.

## Will contain

- **Gantt-style tasking board** — visual plan display
- **Narration panel** — rendered briefings from the decision trace
- **Inject button** — for scenario testing (disruption injection)
- **COMMS-DEGRADED pill** — visual indicator for degraded-mode operation
- **Uncertainty bands** — on grayed-out data sources in degraded mode

## Design notes

- **Offline-first** — must function without network connectivity
- Service worker for offline caching
- All rendering is client-side; the API is optional (degraded-mode support)
