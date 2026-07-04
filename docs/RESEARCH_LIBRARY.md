# Research Library

Status: `source_leads_not_individually_validated`
Last reviewed: 2026-07-04

## Role

This is the official research library for Funding. It is not a decorative reading
list. It routes every technical, mathematical, market, risk, and architecture
decision to evidence that must be reviewed before relevant code is written.

The detailed inventory lives in `REFERENCE_READING_BACKLOG.md`. Official venue
sources live under `research/venues/`.

## Mandatory source workflow

```text
PDF
-> local PDF-to-Markdown conversion
-> logical sectioning
-> complete analysis of the relevant Markdown
-> structured extraction
-> resource card
-> cross-links and claim register
-> contract proposal
-> user validation
-> implementation
```

Never analyze a PDF directly. Work from its Markdown conversion so the evidence is
searchable, versioned, comparable, and reviewable.

Adding a resource does not block unrelated modules. It blocks functionality that
depends on that resource until its relevant content has been analyzed and linked.

## Resource card schema

Every analyzed resource receives:

```yaml
title:
author:
publisher_or_issuer:
year:
edition_or_version:
type: Book | Paper | Documentation | Repository
confidence:
domain:
difficulty:
priority:
source_url_or_identifier:
source_hash:
age_bucket:
analysis_status:
```

And these sections:

- Summary
- Important concepts
- Definitions
- Formulas
- Algorithms
- Good practices
- Traps and failure modes
- Examples
- Parameters
- Cited code
- Pseudocode
- Experiments
- Limitations
- What may be implemented
- What must be tested
- What should be ignored
- Open questions
- Cross-references
- Claims supported
- Contradicting evidence

## Core Strategy v1 activation

| Module | Activate first |
|---|---|
| Funding, futures, basis | Schwager; Carver; Hull; perpetual-funding papers; BIS Crypto Carry; current venue docs |
| Microstructure and execution | Harris; O'Hara; Cartea/Jaimungal/Penalva; current order API docs |
| Backtesting | López de Prado; Aronson; Pardo; Davey; Chan; validation literature |
| Statistics and simulation | Wasserman; Casella/Berger; Glasserman; Hand |
| Risk | McNeil/Frey/Embrechts; Jorion; current venue margin/liquidation docs |
| Architecture and reliability | Kleppmann; Martin; Fowler; Evans; Nygard; Google SRE |

This is section activation, not a requirement to read every resource cover-to-cover
before creating the first repository skeleton.

## Extraction targets by category

### Market microstructure

Order books, price formation, spread, liquidity, slippage, market impact, adverse
selection, maker/taker behavior, order types, hidden costs, and execution priority.

### Algorithmic trading

Research workflow, backtest-to-paper-to-live transition, journalization,
optimization, parameter stability, and common implementation failures.

### Futures and funding

Perpetual pricing, funding formula and schedule, premium/index/mark prices, carry,
basis, convergence, hedge sizing, margin, and liquidation.

### Backtesting and statistics

Lookahead, survivorship, multiple testing, purged validation, walk-forward,
bootstrap, Monte Carlo, confidence intervals, missing data, transaction costs,
stress, and pass/fail design.

### Options

Delta, gamma, vega, theta, skew, convexity, and hedging are context research only.
Options are not Strategy v1.

### Risk

Drawdown, expected shortfall, liquidation, leverage, counterparty, stablecoin,
exchange, API, operational, recovery, and model risk.

### Machine learning

Feature engineering, validation, regime detection, drift, overfit, and feature
importance. ML belongs to a future offline research engine, not Strategy v1 live.

### Software engineering

Boundaries, dependency inversion, testing, CI, observability, audit, replay,
resilience, idempotence, and recovery.

### Open source

Extract architecture, models, failure handling, tests, monitoring, good and bad
patterns, and technical debt. Never copy a strategy or treat code as evidence.

## Completion gate

A resource-dependent module may proceed only when:

- the relevant Markdown sections were analyzed;
- the resource card exists;
- used claims have precise citations;
- limitations and contradictions are recorded;
- contract impacts and falsification tests are explicit;
- any decision-changing proposal has user approval.
