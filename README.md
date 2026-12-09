<div align="center">

# AlgoTrade — Systematic NSE Momentum & F&O Research Platform

**24/7 quantitative research and execution architecture for Indian equities (Nifty 500) and derivatives, backed by falsification-first testing and SSRN papers.**

<p>
  <img src="https://img.shields.io/badge/Status-Live_Paper_%2B_Isolated_Pilot_%C2%B7_F%26O_Research_Track-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
  <a href="https://papers.ssrn.com/abstract=7137361"><img src="https://img.shields.io/badge/Live_Portal-Visit-0891b2?style=for-the-badge" alt="Live Portal" /></a>
</p>

</div>

---

> **Repository Notice:** This public repository is the official **documentation, release-notes, roadmap, and issue-tracking hub** for `AlgoTrade`. To protect intellectual property, credentials, and production security, the underlying source code is maintained privately in `AlgoTrade-core`.

## Overview

AlgoTrade: systematic Indian equities & F&O research platform (Nifty 500 momentum, PIT data validation, SEBI 2026 compliance, fail-closed risk guardrails) behind 3 SSRN papers. Public docs & updates.

## Key Capabilities

- **Published Quantitative Research**: Research harness behind 3 SSRN papers on Nifty 500 cross-sectional momentum, sector-constraint rank dilution, and hysteresis rebalancing.
- **Falsification-First F&O Track**: Date-effective instrument, statutory cost, and margin models (30–45 invariant tests each) gating strategy promotion.
- **Production Risk & NaN Guardrails**: Isolated real-money pilot with fail-closed kill switch, capital ceiling, order idempotency, emergency liquidation, and 3-layer `NaN` poison detection.
- **Operational Scaffolding**: SQLite WAL persistence, automated backup rotation, Telegram alerting, and SEBI 2026 compliance checks.

## High-Level Architecture

```mermaid
flowchart LR
  Feed["Point-in-Time Market & Filing Corpus"] --> NaN["3-Layer NaN & Integrity Filter"]
  NaN --> Research["Walk-Forward & Falsification Harness"]
  NaN --> Live["Paper Book + Isolated Pilot Engine"]
  Live --> Risk["Fail-Closed Kill Switch & Capital Ceiling"]
  Live --> Ops["SQLite WAL · Flask Ops · Telegram Alerts"]
```

## Technology Stack

| Component / Technology |
|---|
| `Python 3.12` |
| `XGBoost` |
| `hmmlearn` |
| `stable-baselines3` |
| `SQLite WAL` |
| `Flask` |
| `Ollama` |
| `Upstox V3` |

## Latest Updates

### PIT Corpus & F&O Falsification Gate (2026-10-24)
- Validated full Point-in-Time filing corpus and timestamp/revision semantics (430+ passing tests).
- Evaluated OPT-FLOW-001 under date-effective cost/margin models (`INCONCLUSIVE -> HOLD`).

See [CHANGELOG.md](./CHANGELOG.md) for the full milestone history and [Releases](../../releases) for tagged announcements.

## Documentation & Governance

- [Changelog & Release History](./CHANGELOG.md)
- [Security & Vulnerability Disclosure](./SECURITY.md)
- [Contributing & Issue Guidelines](./CONTRIBUTING.md)
- [Open an Issue or Feature Request](../../issues/new/choose)

## Contact

- **Author:** Harsh Pandhe
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)
- **LinkedIn:** [linkedin.com/in/harshpandhe](https://www.linkedin.com/in/harshpandhe/)
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
