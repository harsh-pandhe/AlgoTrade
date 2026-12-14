<div align="center">
  <img src="docs/assets/hero_bento.png" alt="AlgoTrade — Systematic NSE Momentum & Falsification Research OS" width="100%" />
</div>

<div align="center">

# AlgoTrade — Systematic NSE Momentum & F&O Research Platform

**24/7 quantitative research and execution architecture for Indian equities (Nifty 500) and derivatives, backed by falsification-first testing and SSRN papers.**

<p>
  <img src="https://img.shields.io/badge/Domain-Quantitative_Finance-0f172a?style=for-the-badge" alt="Domain" />
  <img src="https://img.shields.io/badge/Status-Live_Paper_%2B_Isolated_Pilot_%C2%B7_F%26O_Research_Track-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
  <a href="https://papers.ssrn.com/abstract=7137361"><img src="https://img.shields.io/badge/Live_Portal-Visit-0891b2?style=for-the-badge" alt="Live Portal" /></a>
</p>

<sub>
  <a href="#overview">Overview</a> ·
  <a href="#metrics">Metrics &amp; Validation</a> ·
  <a href="#architecture">System Architecture</a> ·
  <a href="#runtime-flow">Runtime Flow</a> ·
  <a href="#lifecycle">Lifecycle</a> ·
  <a href="#subsystems">Subsystems</a> ·
  <a href="#roadmap">Roadmap &amp; Releases</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#contact">Contact</a>
</sub>

</div>

---

> **Dual-Repository Security Notice:** This public repository is the official **product showcase, architecture documentation, changelog, roadmap, and issue-tracking hub** for `AlgoTrade`. To protect proprietary source code, credentials, and production security, the underlying implementation is maintained privately in `AlgoTrade-core`.

<a name="overview"></a>
## 1. Overview & Motivation

### The Problem
Retail and indie algorithmic trading systems frequently overfit backtests, ignore Indian statutory transaction costs, silently pass `NaN` data-vendor glitches into live risk monitors, and promote strategies without strict out-of-sample falsification.

### The Solution
**AlgoTrade** pairs a 24/7 Nifty 500 momentum execution engine and an isolated real-money pilot with a rigorous, falsification-first research harness—producing three SSRN papers on walk-forward ML failure modes, sector-constraint rank dilution, and hysteresis rebalancing.

### Key Capabilities
- **Published Quantitative Research**: Research harness behind 3 SSRN papers on Nifty 500 cross-sectional momentum, sector-constraint rank dilution, and hysteresis rebalancing.
- **Falsification-First F&O Track**: Date-effective instrument, statutory cost, and margin models (30–45 invariant tests each) gating strategy promotion.
- **Production Risk & NaN Guardrails**: Isolated real-money pilot with fail-closed kill switch, capital ceiling, order idempotency, emergency liquidation, and 3-layer `NaN` poison detection.
- **Operational Scaffolding**: SQLite WAL persistence, automated backup rotation, Telegram alerting, and SEBI 2026 compliance checks.

---

<a name="metrics"></a>
## 2. Verified Metrics & Validation

| Metric / Dimension | Observed Result | Scope & Notes |
|---|---|---|
| **SSRN Publications** | `3 papers published` | Walk-forward Nifty 500 studies with Stationary Block Bootstrap & Jobson–Korkie–Memmel tests |
| **Automated Tests** | `430+ passing tests` | Includes 30–45 invariant tests per F&O instrument/cost/margin model and 7 NaN regression tests |
| **Risk Guardrails** | `3-layer NaN + kill switch` | Source filtering, explicit `math.isnan()`, capital ceiling, order idempotency, emergency liquidation |
| **F&O Falsification Gate** | `Promote-or-Hold discipline` | OPT-FLOW-001 held at `INCONCLUSIVE -> HOLD` until empirical evidence justifies live risk |

---

<a name="architecture"></a>
## 3. System Architecture

```mermaid
flowchart LR
  Feed["Point-in-Time Market & Filing Corpus"] --> NaN["3-Layer NaN & Integrity Filter"]
  NaN --> Research["Walk-Forward & Falsification Harness"]
  NaN --> Live["Paper Book + Isolated Pilot Engine"]
  Live --> Risk["Fail-Closed Kill Switch & Capital Ceiling"]
  Live --> Ops["SQLite WAL · Flask Ops · Telegram Alerts"]
```

---

<a name="runtime-flow"></a>
## 4. End-to-End Runtime Flow

```mermaid
sequenceDiagram
  autonumber
  participant Feed as Upstox V3 / PIT Filing Feed
  participant Guard as 3-Layer NaN & Integrity Filter
  participant Model as Regime & Momentum Scorer
  participant Risk as Capital Ceiling & Kill Switch
  participant Book as Paper Book / Isolated Pilot
  Feed->>Guard: Market ticks & corporate actions
  Guard-->>Risk: Halt immediately if NaN or feed anomaly
  Guard->>Model: Clean point-in-time cross-section
  Model->>Risk: Target weights & hysteresis buffer
  Risk->>Book: Idempotent order execution + SQLite WAL log
```

---

<a name="lifecycle"></a>
## 5. Operational State Lifecycle

```mermaid
stateDiagram-v2
  [*] --> Hypothesis: Define Strategy Spec
  Hypothesis --> InvariantTests: Run 30-45 Cost/Margin Invariants
  InvariantTests --> Falsification: Walk-Forward + Bootstrap p-values
  Falsification --> HoldOrKill: Fails Significance (e.g. OPT-FLOW-001)
  Falsification --> PaperBook: Passes Statistical Gate
  PaperBook --> IsolatedPilot: Bounded Live Capital + Kill Switch
```

---

<a name="subsystems"></a>
## 6. Subsystems & Technology Stack

### Core Subsystems

| Subsystem | Role | Technical Summary |
|---|---|---|
| **PIT Data & Filing Corpus** | Leakage-Free Ingestion | Point-in-Time timestamps and revision semantics validated forensically before strategy backtests. |
| **Research Harness** | Falsification-First | Walk-forward evaluation under realistic Indian STT/brokerage/slippage friction and bootstrap significance tests. |
| **Execution & Risk Engine** | Fail-Closed Pilot | Paper book + isolated real-money track via Upstox V3 with kill switches and SQLite WAL persistence. |
| **Ops & Compliance** | SEBI 2026 & Monitoring | Flask ops dashboard, Telegram real-time alerting, automated backup rotation, and local Ollama synthesis. |

### Technology Stack
`Python 3.12` `XGBoost` `hmmlearn` `stable-baselines3` `SQLite WAL` `Flask` `Ollama` `Upstox V3`

---

<a name="roadmap"></a>
## 7. Roadmap & Recent Releases

### Milestone Matrix

| Milestone | Status | Summary |
|---|---|---|
| **SSRN Momentum & Cost Papers (1–3)** | `Published` | Published negative XGBoost result, sector-cap rank dilution, and hysteresis rebalancing studies. |
| **Point-in-Time Fundamental Corpus (EQ-004)** | `Completed` | Forensic PIT validation and revision timestamp hardening. |
| **F&O Falsification & Live Pilot Window** | `Active` | Running paper-vs-live slippage tracking and OPT-FLOW-001 evaluation. |

### Recent Release Notes

### Public Research & Architecture Portal (2026-12-09)
- Published public documentation, safety postmortems, and SSRN paper links while keeping live execution and strategy code private.

### PIT Corpus & F&O Falsification Gate (2026-10-24)
- Validated full Point-in-Time filing corpus and timestamp/revision semantics (430+ passing tests).
- Evaluated OPT-FLOW-001 under date-effective cost/margin models (`INCONCLUSIVE -> HOLD`).

Full milestone history: [CHANGELOG.md](./CHANGELOG.md) · Tagged releases: [GitHub Releases](../../releases)

---

## 8. Governance, Security & Feedback

| Resource | Purpose | Link |
|---|---|---|
| **Changelog** | Chronological milestone & release log | [CHANGELOG.md](./CHANGELOG.md) |
| **Security Policy** | Private vulnerability disclosure (`harshpandhehome@gmail.com`) | [SECURITY.md](./SECURITY.md) |
| **Contributing** | Bug reports, feature requests, and docs PR workflow | [CONTRIBUTING.md](./CONTRIBUTING.md) |
| **License Notice** | Proprietary source protection & public docs terms | [LICENSE](./LICENSE) |
| **Issue Tracker** | Report bugs or request features cleanly | [Open an Issue](../../issues/new/choose) |

---

<a name="faq"></a>
## 9. Frequently Asked Questions

<details>
<summary><strong>Where can I read the research papers?</strong></summary>

All three papers are publicly available on SSRN (starting at https://papers.ssrn.com/abstract=7137361).

</details>

<details>
<summary><strong>Why are live execution strategies private?</strong></summary>

Broker integrations, live order-routing logic, and proprietary alpha signals are kept private in `AlgoTrade-core`.

</details>

---

<a name="contact"></a>
## Contact & Links

<p align="center">
  <a href="https://harshpandhe.com"><img src="https://img.shields.io/badge/Portfolio-harshpandhe.com-0891b2?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://cal.com/harshpandhe"><img src="https://img.shields.io/badge/Book_a_15--min_chat-Cal.com-7c3aed?style=for-the-badge" alt="Book a call" /></a>
  <a href="https://www.linkedin.com/in/harshpandhe/"><img src="https://img.shields.io/badge/LinkedIn-Harsh_Pandhe-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://x.com/HarshPandhe"><img src="https://img.shields.io/badge/X-@HarshPandhe-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="https://dev.to/harshpandhe"><img src="https://img.shields.io/badge/Dev.to-harshpandhe-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white" alt="Dev.to" /></a>
  <a href="mailto:harshpandhehome@gmail.com"><img src="https://img.shields.io/badge/Email-harshpandhehome@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

- **Maintainer:** [Harsh Pandhe](https://github.com/harsh-pandhe) · Navi Mumbai, India
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)

