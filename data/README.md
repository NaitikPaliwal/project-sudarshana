# data/

Data directory — **never committed to version control**.

## Structure

```
data/
├── synthetic/    # output from the seeded scenario generator
├── seeds/        # seed files for reproducible scenarios (committed)
└── README.md     # ← you are here
```

## Data strategy

- **No historical repair logs exist** — stated openly, not hidden
- **Seeded synthetic scenario generator** produces fleets, crews, duty states, and
  disruption streams, reproducible from the seed alone
- **Open proxy datasets** may be used for validation where available
- CP-SAT solved to optimality on small instances serves as the exact baseline

## Seeds

The `seeds/` directory contains seed configuration files that produce reproducible
scenarios. These ARE committed to version control.

### Named test scenarios (falsifiable)

| Scenario | Inject | Expected system response |
|----------|--------|------------------------|
| Unserviceable tail | One aircraft goes U/S at 0600 | Repair at dependency root; briefs outside boundary unchanged |
| Threat ring pop-up | SAM envelope activates mid-sortie | A* re-routes through safe corridor |
| Data-link loss | Comms degrade to partial | PROVISIONAL plan from available data; upgrade proposed on reconnect |
