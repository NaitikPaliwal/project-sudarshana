# 🛡️ Project SUDARSHANA — SIH26250

> **Dynamic Air Operations & Resource Optimisation**
> Ministry of Defence · Smart India Hackathon 2026

*Vishnu's discus: re-engages on every disruption, never misses, never breaks.*

---

## Problem Statement

**SIH26250 — Air Power: Dynamic Air Operations & Resource Optimisation**

An Air Tasking Order (ATO) is built over a 72–96 hour planning cycle (JP 3-30). When a
disruption hits mid-execution — an aircraft goes unserviceable, a threat ring activates, a
data-link drops — the legacy re-plan takes hours of staff-officer coordination. The mission
doesn't wait.

SUDARSHANA is an **AI-assisted re-planning engine** that repairs a live air tasking order under
disruption instead of rebuilding it.

### Three guarantees — by construction, not by testing

| # | Guarantee | How |
|---|-----------|-----|
| 1 | **Never illegal** | Referee gate rejects any plan violating hard constraints |
| 2 | **Never un-survivable** | Threat-aware A* re-routes around active threat volumes |
| 3 | **Never "no plan"** | Fallback hierarchy: repair → relax-soft (logged) → last feasible → human escalation |

---

## Architecture — Predict → Optimise → Referee

```
┌──────────┐    ┌──────────┐    ┌───────────┐    ┌──────────┐    ┌──────────────┐
│  INGEST  │───▶│ PREDICT  │───▶│ OPTIMISE  │───▶│ REFEREE  │───▶│ TASKING      │
│          │    │   [ML]   │    │           │    │ [DETERM] │    │   BOARD      │
│ ATO ·    │    │ what     │    │ anytime   │    │ hard     │    │ plan ·       │
│ service- │    │ breaks   │    │ repair ·  │    │ constr · │    │ narration ·  │
│ ability ·│    │ next ·   │    │ warm      │    │ threat   │    │ audit        │
│ crew ·   │    │ which    │    │ start     │    │ gate     │    │ record       │
│ threat   │    │ repair   │    │           │    │          │    │              │
│          │    │ holds    │    │           │    │          │    │              │
└──────────┘    └──────────┘    └───────────┘    └──────────┘    └──────────────┘
       ▲                              ▲                                │
       │          DISRUPTION          │      FALLBACK (dashed)         │
       └──────────────────────────────┼────────────────────────────────┘
                                      │
                          repair → relax-soft → last feasible → human
```

**Objective:** `Σ priority × P(success) − α·churn − β·delay`

---

## Five X-Factors

| # | X-Factor | What it fixes |
|---|----------|---------------|
| X1 | **Cascade Containment** | Disruption modelled as a dependency graph; repair cuts blast at root — briefs outside the boundary never change |
| X2 | **Threat-Aware Referee** | Feasible ≠ survivable; threat rings + A* safe-corridor re-route |
| X3 | **Degraded Command-Post Mode** | Legal plans from partial data, PROVISIONAL flags, auto-upgrade on reconnect |
| X4 | **Expected Mission Value** | Optimise delivered effect (`Σ priority × P(success)`), not sorties flown |
| X5 | **Explainable Narration** | Briefings rendered from the decision trace — no LLM, auditable |

---

## Tech Stack

| Layer | Technology | Licence / Note |
|-------|-----------|----------------|
| Language | Python 3.11+ | — |
| ML | PyTorch (LSTM disruption predictor) | BSD |
| Exact solver baseline | Google OR-Tools CP-SAT | Apache-2.0, on-prem |
| Metaheuristic | Adaptive Large Neighbourhood Search (ALNS) | — |
| Graph engine | NetworkX (dependency graph) | BSD |
| Corridor router | Modified A* (from PolarNav heritage) | — |
| API | FastAPI | MIT |
| Frontend | Offline PWA (tasking board) | — |
| Deployment | **Entirely on-premises — no cloud call at runtime** | MoD compliant |

---

## Directory Structure

```
sudarshana/
├── README.md                   # ← you are here
├── .env.example                # environment variable template
├── .gitignore                  # git ignore rules
├── LICENSE                     # Apache-2.0
├── CONTRIBUTING.md             # contribution guidelines
├── SECURITY.md                 # security policy & disclosure
│
├── config/                     # configuration files
│   └── README.md               # config documentation
│
├── core/                       # shared domain types, constraints, objective
│   └── README.md
│
├── services/                   # one folder per pipeline stage
│   ├── ingest/                 # ATO + serviceability + crew + threat ingestion
│   │   └── README.md
│   ├── predict/                # LSTM disruption predictor
│   │   └── README.md
│   ├── optimise/               # ALNS warm-start repair engine
│   │   └── README.md
│   ├── referee/                # deterministic constraint gate + threat check
│   │   └── README.md
│   ├── board/                  # tasking board output + audit log
│   │   └── README.md
│   ├── threat_router/          # A* safe-corridor routing (X2)
│   │   └── README.md
│   ├── cascade/                # dependency graph + blast containment (X1)
│   │   └── README.md
│   ├── degraded_mode/          # partial-data planning + PROVISIONAL flags (X3)
│   │   └── README.md
│   └── narration/              # deterministic template briefings (X5)
│       └── README.md
│
├── models/                     # trained model artefacts / checkpoints
│   └── README.md
│
├── api/                        # FastAPI application
│   └── README.md
│
├── ui/                         # offline PWA tasking board
│   └── README.md
│
├── data/                       # data directory (never committed)
│   ├── synthetic/              # seeded scenario generator output
│   ├── seeds/                  # seed files for reproducible scenarios
│   └── README.md
│
├── tests/                      # test suite
│   ├── unit/                   # unit tests per service
│   ├── integration/            # cross-service integration tests
│   ├── scenarios/              # named scenario injects (the three falsifiable scenarios)
│   └── README.md
│
├── scripts/                    # utility scripts (generate data, benchmarks, etc.)
│   └── README.md
│
└── logs/                       # runtime logs (never committed)
    └── .gitkeep
```

---

## Hard Constraints (modelled)

- Crew rest & duty limits (parameterised, set by operator)
- Aircraft-type compatibility
- Fuel constraints
- Maintenance windows
- Runway / turnaround capacity
- Active threat volumes

---

## Metrics — what will be measured

| Metric | How measured | Against what | Status |
|--------|-------------|--------------|--------|
| Feasibility of emitted plans | Referee rejection by construction; cross-checked vs CP-SAT `INFEASIBLE` proof | — | **100% by construction** |
| Optimality gap | % vs CP-SAT solved to `OPTIMAL` on small scenarios; vs best bound on large | CP-SAT | `[PENDING-BENCH]` |
| Re-solve latency (cold vs warm) | Same scenario, cold solve vs warm-start repair, wall-clock | — | `[PENDING-BENCH]` · target < 5 s |
| Schedule stability | Start-time deviation + sequence deviation vs prior plan | Ouelhadj & Petrovic (2009) definition | `[PENDING-BENCH]` |
| Expected mission value | Σ priority × P(success); P uncalibrated — reported as a score | — | `[PENDING-BENCH]` |

> **Honesty rule:** No unmeasured number appears as a result. Design targets are labelled as
> targets. `[PENDING-BENCH]` means genuinely pending.

---

## MoD Compliance

- **On-premises** — no cloud dependency at runtime
- **No proprietary solver** — Apache-2.0 (OR-Tools)
- **Human-on-the-loop** — proposes inside distributed control; command stays human (IAP 2000-22)
- **Audit log** — hash-chained record of every plan, rejection, and binding constraint
- **Reproducible** — seeded synthetic generator; deterministic referee

---

## Team — Zero Output

2nd-year undergrads, Chandigarh University.

**Heritage:** Won internal round (Tekathon 5.0) with **PolarNav AI** (SIH26059) — offline edge
AI for Antarctic navigation (U-Net + LSTM drift + modified A* + offline dashboard).

| Component reuse | PolarNav origin | SUDARSHANA role |
|----------------|-----------------|-----------------|
| Modified A* | Ice-aware pathfinding | Threat-corridor router (X2) |
| LSTM | Drift prediction | Disruption predictor |
| Deterministic gate | Jataveda safety gate | Referee |
| Offline-first philosophy | Edge deployment | Degraded command-post mode (X3) |

---

## Setup

```bash
# 1. Clone the repository
git clone <repo-url>
cd sudarshana

# 2. Copy environment template
cp .env.example .env
# Edit .env with your configuration

# 3. Create virtual environment
python -m venv .venv
source .venv/bin/activate  # Linux/Mac
# .venv\Scripts\activate   # Windows

# 4. Install dependencies (when requirements.txt is ready)
# pip install -r requirements.txt

# 5. Run tests (when implemented)
# pytest tests/
```

---

## Licence

Apache-2.0 — see [LICENSE](./LICENSE).

---

> *"Every air staff has a plan. Ours is a reflex."*
