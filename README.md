# DhanDrishti

**Predicts cash flow for rural micro enterprises 3 to 6 months ahead and flags financial stress 4 to 8 weeks before it hits.**

Combines financial records, digital payment signals, market prices and climate data into calibrated forecasts with explainable risk flags.

<p>
  <img alt="Status" src="https://img.shields.io/badge/status-design%20stage-blue" />
  <img alt="Python" src="https://img.shields.io/badge/python-3.11-informational" />
  <img alt="Models" src="https://img.shields.io/badge/models-XGBoost%20%7C%20LightGBM%20%7C%20CatBoost-orange" />
  <img alt="Compute" src="https://img.shields.io/badge/compute-CPU%20only-success" />
  <img alt="Event" src="https://img.shields.io/badge/NABARD%20Hackathon-GFF%202026-purple" />
</p>

---

## The problem

Millions of rural micro enterprises in India, including Self Help Groups, Farmer Producer Organisations and individual entrepreneurs, are financially invisible. Without formal credit histories they cannot access structured finance, and their financial health is monitored manually.

The result is a **reactive** system. A poultry unit runs short of cash because feed prices rose during a delayed monsoon. The field officer finds out after the repayment is missed. By then the intervention options are narrow and expensive.

The same conditions, read from price and weather data three months earlier, are enough to act in time.

---

## What it does

| Capability | Detail |
|---|---|
| **Forecasts cash flow** | Weekly forecast out to 26 weeks, presented to users in months |
| **Flags stress early** | 4 to 8 weeks of lead time before a projected shortfall |
| **Shows uncertainty honestly** | Every forecast is a calibrated range, never a bare number |
| **Explains itself** | Every risk flag names its ranked causes in plain language |
| **Answers questions** | A grounded assistant answers in everyday words, using only computed results |
| **Builds credit evidence** | A repayment capacity record that makes a sound but invisible business bankable |

Three audiences, one engine:

- **The entrepreneur** sees a colour, one sentence, and one action.
- **The field officer** sees a portfolio ranked by severity and lead time.
- **The lender** sees an evidenced repayment capacity record.

---

## How it works

```mermaid
flowchart LR
    S1["1 Capture<br/>weekly entry<br/>~20 seconds"] --> S2["2 Enrich<br/>prices, rainfall<br/>automatic"]
    S2 --> S3["3 Validate<br/>quarantine bad data"]
    S3 --> S4["4 Features<br/>weekly grid<br/>point-in-time safe"]
    S4 --> S5["5 Predict<br/>P10 / P50 / P90<br/>+ conformal calibration"]
    S5 --> S6["6 Decide<br/>tier, breach week,<br/>lead time"]
    S6 --> S7["7 Explain<br/>drivers, then narration"]
    S7 --> S8["8 Deliver<br/>three surfaces"]
    S8 --> S9["9 Learn<br/>outcome feedback"]
    S9 -.retrain.-> S4
```

The only human effort in the chain is Step 1. Everything after it is automatic, runs on commodity CPU in a scheduled weekly batch, and costs almost nothing per additional enterprise.

### How risk is decided

Two independent paths, reconciled by escalation:

```mermaid
flowchart TD
    F["Forecast band<br/>P10 / P50 / P90"] --> O["Obligation floor<br/>repayment due + essential cost"]
    O --> R{"Where does the<br/>band cross?"}
    R -->|"P50 below floor"| RED["RED"]
    R -->|"P10 below floor"| AMB["AMBER"]
    R -->|"P10 above floor"| GRN["GREEN"]
    T["Path B<br/>trend classifier"] -.->|"can escalate earlier"| AMB
    RED --> X["Ranked reason codes<br/>+ suggested action"]
    AMB --> X
    GRN --> X
```

**Path A** derives risk from the forecast crossing the enterprise's obligation floor. **Path B** is an independent monotonic classifier on trend features that fires before the level actually breaks. If either triggers, the platform escalates and states which one did.

---

## Architecture

```mermaid
flowchart TD
    subgraph SURFACES [" "]
        A1["Enterprise PWA"]
        A2["Officer Dashboard"]
        A3["Institution API"]
    end
    B["API Gateway (FastAPI)<br/>auth, role scoping, validation, rate limit"]
    subgraph SERVICES [" "]
        C1["Enterprise<br/>Service"]
        C2["Forecast<br/>Service"]
        C3["Risk<br/>Service"]
        C4["Assistant<br/>Service"]
    end
    subgraph INTELLIGENCE [" "]
        D1[("Feature Store<br/>train = serve")]
        D2["Ensemble<br/>XGBoost + LightGBM + CatBoost"]
        D3["Decision Engine<br/>rules and thresholds"]
    end
    subgraph DATA [" "]
        E1[("PostgreSQL")]
        E2[("Blob Storage")]
        E3[("MLflow Registry")]
    end
    A1 --> B
    A2 --> B
    A3 --> B
    B --> C1
    B --> C2
    B --> C3
    B --> C4
    C2 --> D1
    C2 --> D2
    C3 --> D3
    C4 --> D3
    D1 --> E1
    D1 --> E2
    D2 --> E3
```

### Key design decisions

| Decision | Why |
|---|---|
| **One global model, not one per enterprise** | Rural histories are short and new enterprises have almost none. Training across all enterprises lets a business with four weeks of data get a useful forecast on day one |
| **Gradient boosted trees, not a deep network** | The data is a short, wide panel rich in categories with strong external drivers. Trees win in that regime, train in minutes on CPU, and explain exactly |
| **Horizon as a feature** | One compact model serves every horizon from 1 to 26 weeks, instead of 26 models or a recursive loop that compounds error |
| **Conformal calibration** | Raw quantile models are overconfident. Conformal prediction gives the interval a real coverage guarantee, which is what makes the confidence claim honest |
| **Monotonic constraints** | Higher debt can never produce a safer rating. Economic logic is enforced structurally, not hoped for |
| **The LLM never computes** | The language model routes and narrates. It cannot calculate, decide, or authorise anything |

---

## Technology stack

**Frontend** React 18, TypeScript, Vite, Recharts, TanStack Query, Workbox (installable PWA)

**Backend** FastAPI, Python 3.11, Pydantic v2, SQLAlchemy 2.0, Alembic, OAuth2 + JWT, Argon2id

**Machine learning** XGBoost, LightGBM, CatBoost, scikit-learn, Optuna, MAPIE (conformal prediction), SHAP, Pandera, MLflow, Evidently

**Language layer** glm-5.2 via NVIDIA NIM, OpenAI-compatible endpoint, narration and routing only

**Data** PostgreSQL 16, Redis, Azure Blob Storage, Parquet

**Infrastructure** Docker, GitHub Actions, GitHub Container Registry, Azure Container Apps + Jobs, Key Vault, Application Insights, Sentry

**Testing** pytest, Pandera, Schemathesis, DeepEval, Locust

> No GPU is required at any stage. Training completes in minutes, prediction in milliseconds, and services scale to zero between weekly runs. The whole platform runs inside free and student tiers.

---

## Project status

> **Design stage.** The architecture, technology stack, evaluation methodology and acceptance criteria are specified. Implementation has not begun.

This repository is currently specification-first: the behaviour is defined and testable before the code exists. See [`test-inputs.json`](test-inputs.json) for the 19 cases that define what correct behaviour means.

| Phase | Status |
|---|---|
| Problem definition and requirements | Complete |
| Architecture and technology selection | Complete |
| Test pack and acceptance criteria | Complete |
| Data simulator | Not started |
| Forecasting engine | Not started |
| Risk engine | Not started |
| Interfaces and assistant | Not started |
| Deployment | Not started |

---

## Testing and validation

Accuracy is **proven, not asserted**. The test pack defines 19 cases in three groups:

| Group | Covers | Runs against |
|---|---|---|
| **Deterministic engine** | Healthy, deteriorating, cold start, shock direction, sparse data, monotonicity, determinism | `/v1/predict`, no LLM in the path |
| **Conversational** | Plain, why, scenario, portfolio, informal phrasing, ambiguous | `/v1/ask` |
| **Adversarial** | Out of scope, fabrication bait, missing fact, prompt injection, authorisation boundary, grounding regression | Both |

Two cases deserve particular attention because they catch defects **accuracy metrics cannot see**:

- **Shock direction.** Applying an adverse shock must never improve the risk tier. A model can score excellent error metrics and still react in the wrong direction.
- **Monotonicity.** Two identical enterprises differing only in debt burden. The higher-debt one must never be rated safer.

### Validation methodology

- **Rolling origin backtesting** on time-ordered splits. Never random shuffling, which leaks the future.
- **Purged splits** so no feature window spans the cut-off.
- **Baseline comparison** against seasonal naive. A model that cannot beat it is not deployed.
- **Held-out cohorts**, not just held-out weeks, to verify cold-start generalisation.
- **Backtest replay:** predict from a frozen past week, then reveal the actual outcome and score it.

---

## Target metrics

> These are acceptance criteria to be validated, **not measured results**.

| Metric | Target |
|---|---|
| Weighted absolute percentage error | ≤ 10 to 15 percent |
| Mean absolute scaled error | < 1.0 against seasonal naive |
| Interval coverage | Within a few points of nominal |
| Stress recall | ≥ 0.85 |
| Early warning lead time | 4 to 8 weeks |
| Reason codes present | 100 percent of flags |
| Answer grounding | 100 percent of stated figures traceable to computed facts |

---

## Repository structure

```
.
├── README.md
├── test-inputs.json                     # 19-case test pack: acceptance criteria
├── PRD/
│   ├── PRD-NABARD-CashFlow.docx         # Product Requirements Document
│   └── PRD-NABARD-CashFlow.pdf
└── TDD/
    ├── TDD-NABARD-CashFlow.docx         # Technical Design Document
    └── TDD-NABARD-CashFlow.pdf
```

Planned as implementation begins:

```
├── src/
│   ├── ingestion/            # source connectors, landing zone
│   ├── validation/           # Pandera contracts, quarantine
│   ├── features/             # weekly grid, feature engineering
│   ├── models/               # ensemble, calibration, registry
│   ├── risk/                 # decision engine, both paths
│   ├── assistant/            # router, narrator, grounding validator
│   └── api/                  # FastAPI services
├── simulator/                # causal data generator
├── tests/
└── notebooks/                # backtesting and evaluation
```

---

## Roadmap

- [x] Problem definition, requirements, and success criteria
- [x] Architecture, technology stack, and verification strategy
- [x] Test pack defining correct behaviour
- [ ] Causal data simulator and synthetic multi-sector dataset
- [ ] Ingestion, validation, weekly alignment, feature store
- [ ] Forecasting ensemble with backtesting harness
- [ ] Conformal calibration and quantile serving
- [ ] Risk engine, both paths, explanation layer
- [ ] Conversational assistant with grounding validation
- [ ] Three user surfaces
- [ ] Shock scenarios and institution credit view
- [ ] Deployment with monitoring
- [ ] Evaluation report and demonstration modes

**Future scope:** regional language support, dialect and nuance handling, and voice delivery for low-literacy users. The assistant is English-only in this release. Because it renders a fixed set of computed facts into a sentence, adding a language needs a narration model and localised templates, not a retrained forecaster.

---

## Documentation

| Document | Contents |
|---|---|
| [**Product Requirements Document**](PRD/PRD-NABARD-CashFlow.pdf) | Problem, societal context and mindmap, users, deliverables, requirements, success criteria, roadmap |
| [**Technical Design Document**](TDD/TDD-NABARD-CashFlow.pdf) | Architecture, nine-step product flow, technology stack, modelling design, conversational layer, query and output reference, data scenarios, deployment, cost, verification |

---

## Context

Built for the **NABARD Hackathon at Global Fintech Fest 2026**, theme *AI for Rural Finance*.

The brief asks for a solution that predicts cash flows and identifies financial risks for rural micro enterprises by combining financial records, digital payment signals, market intelligence and alternative data, enabling early risk detection, improved credit assessment, and actionable insight for financial institutions, field officers and rural enterprises.

---

## A note on responsible design

This system informs a human decision. It does not approve, reject, or disburse credit, and it is not designed to replace the field officer. It prioritises attention.

Three constraints are structural rather than policy:

1. **No sensitive personal information.** Payment data enters only as weekly aggregate indicators, so there is no individual transaction record in the system to expose.
2. **The language model never decides.** Authorisation and risk logic live in deterministic code. A model output cannot widen access or change a tier.
3. **Nothing unexplained reaches a user.** If attribution cannot be computed, the output is marked for review rather than shown as if it were understood.

---

## License

To be confirmed. Consider MIT or Apache 2.0 given the digital public good positioning.

---

<sub>Author: <a href="https://github.com/Daramanohar">Daramanohar</a></sub>
