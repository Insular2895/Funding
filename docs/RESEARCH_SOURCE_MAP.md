# Research Source Map

## Status and use

This catalog combines the research briefs received on 2026-06-14 and 2026-07-04
into a navigable source-activation map. It exists to guide research before code.

- `source_lead`: relevant lead, exact citation and applicability still to verify.
- `primary_preferred`: use current official or primary material first.
- `reference`: durable conceptual source, not a current API or market fact.

Nothing in this file changes Strategy Contract v1. Each implementation proposal
must cite the exact sources actually reviewed.

## Activation map

| Coding or research question | Activate first |
|---|---|
| Funding mechanics, schedule, mark price, liquidation | Relevant venue sheet and official docs; perpetual-funding papers |
| Net funding opportunity and capacity | Crypto Carry research; exchange fees/margin docs; microstructure and execution sources |
| Basis and dated-futures carry | BIS/Management Science crypto carry; CME and Deribit futures docs |
| Robust backtest or calibration | López de Prado; Chan; QuantConnect Lean; walk-forward and out-of-sample literature |
| Multi-leg execution and slippage | Harris; O'Hara; Cartea; official exchange APIs; Hummingbot/NautilusTrader as implementation references |
| Risk, sizing, and portfolio allocation | Carver; Narang; Grinold & Kahn; Ilmanen |
| Strategy decay, crowding, regime change | López de Prado; AQR style-premia research; limits-of-arbitrage and market-clustering papers |
| Statistical arbitrage candidate | Gatev; Krauss; Zhu; Chan; cointegration and mean-reversion literature |
| Intermarket or lead-lag candidate | Murphy; Pring; multivariate time-series and lead-lag research; BIS/Fed/ECB/IMF data |
| Runtime architecture | Official exchange APIs; event-driven architecture; TimescaleDB/ClickHouse/QuestDB; Prometheus/Grafana |
| Low-latency feasibility | FIX Trading Community; QuickFIX; Aeron/LMAX; STAC; CppCon/ACCU material |

## Reference library and venue maps

- `RESEARCH_LIBRARY.md`: extraction workflow and completion gate.
- `REFERENCE_READING_BACKLOG.md`: user-provided books, papers, docs, and repos;
  status `source_leads_not_individually_validated`; SHA-256
  `9e444accbdbc2a70069d2e956760e5d1053f24e497cebd219ca8e756335a0143`.
- `research/venues/`: official-source capability maps accessed on 2026-07-04.

Activate only the sections relevant to the module. Record the references actually
reviewed, their age bucket, limitations, and current official refresh sources.

## A. Funding and cash-and-carry

### Primary and official sources

- Binance Spot and USD-M Futures API documentation (`primary_preferred`)
- Binance Academy funding-rate material (`primary_preferred`)
- CME Bitcoin and Ether futures education/documentation (`primary_preferred`)
- Deribit Academy, Insights, and futures documentation (`primary_preferred`)
- Bybit and OKX funding, basis, margin, and API documentation (`primary_preferred`)

### Research leads

- *Crypto Carry*, BIS, Schmeling, Schrimpf, and Todorov (`source_lead`)
- Published *Crypto Carry* research in Management Science (`source_lead`)
- *Fundamentals of Perpetual Futures* (`source_lead`)
- Ackerer et al., *Perpetual Futures Pricing* (`source_lead`)
- Research on funding-rate mechanisms and spot/futures arbitrage (`source_lead`)
- Research on ETF carry and limits of arbitrage in segmented Bitcoin markets
  (`source_lead`)

### Required questions before implementation

- Is the observed rate capturable after all entry, holding, exit, and margin costs?
- Is the funding schedule reconstructed from venue truth rather than assumed?
- What breaks under funding flips, basis stress, liquidation pressure, or capacity?

## B. Backtesting, validation, and decay

### Reference books and research

- Marcos López de Prado, *Advances in Financial Machine Learning* (`reference`)
- Ernest Chan, *Quantitative Trading* and *Algorithmic Trading* (`reference`)
- Robert Carver, *Systematic Trading* and qoppac material (`reference`)
- Rishi Narang, *Inside the Black Box* (`reference`)
- Papers on backtest overfitting, limits of arbitrage, crowded trades, and market
  clustering (`source_lead`)

### Implementation references

- QuantConnect Lean and documentation (`source_lead`)
- NautilusTrader (`source_lead`)
- Hummingbot documentation and GitHub (`source_lead`)

### Required questions before implementation

- Is every feature available at decision time?
- Are fees, slippage, latency, partial fills, and missing data stressed?
- Does performance survive walk-forward, out-of-sample, regime, and capacity tests?
- Is degradation monitored after deployment?

## C. Microstructure and execution

### Core references

- Larry Harris, *Trading and Exchanges* (`reference`)
- Maureen O'Hara, *Market Microstructure Theory* (`reference`)
- Cartea, Jaimungal, and Penalva, *Algorithmic and High-Frequency Trading*
  (`reference`)
- Barry Johnson, *Algorithmic Trading & DMA* (`reference`)
- Robert Kissell, transaction-cost and execution research (`reference`)

### Technical references

- FIX Trading Community and QuickFIX/QuickFIX-J (`primary_preferred`)
- Aeron, LMAX Disruptor, and Mechanical Sympathy (`source_lead`)
- STAC Research benchmarks (`source_lead`)
- Jane Street, Optiver, Hudson River Trading, and related engineering publications
  (`source_lead`)

Low-latency topics such as kernel bypass, DPDK, RDMA, colocation, PTP, and FPGA are
context for feasibility analysis. They are not current Funding Bot requirements.

## D. Risk, portfolio, and factor context

- Grinold and Kahn, *Active Portfolio Management* (`reference`)
- Antti Ilmanen, *Expected Returns* (`reference`)
- Andrew Ang, *Asset Management* (`reference`)
- AQR research on factor investing, style premia, timing, and crowding
  (`source_lead`)
- Perry Kaufman and position-sizing literature (`reference`)
- Campbell, Lo, and MacKinlay; Tsay time-series references (`reference`)

Use these sources to challenge sizing, diversification, capacity, and decay. They do
not authorize adding directional factor bets to Strategy v1.

## E. Future-product research

### Statistical Arbitrage Intelligence

- Gatev, Goetzmann, and Rouwenhorst, pairs-trading research (`source_lead`)
- Krauss, statistical-arbitrage pairs-trading review (`source_lead`)
- Zhu, recent pairs-trading profitability research (`source_lead`)
- Cointegration, mean-reversion, z-score, and multivariate time-series research
  (`source_lead`)

### Intermarket and Lead-Lag Intelligence

- John Murphy and Martin Pring, intermarket references (`reference`)
- Lead-lag market-microstructure and cross-asset research (`source_lead`)
- BIS, Federal Reserve, ECB, IMF, NBER, FRED, CFTC COT, and Fama-French sources
  (`primary_preferred`)
- Sector rotation, macro surprise, ETF flow, futures positioning, and correlation
  breakdown research (`source_lead`)

### Optional later research

- Volatility and options: Euan Sinclair, Sheldon Natenberg, John Hull
- Data exploration: Nasdaq Data Link, Stooq, Yahoo Finance, Polygon, Alpha Vantage,
  QuantStart, Quantpedia, and Portfolio Visualizer
- Videos and practitioner material, including Bymonk, are discovery leads only and
  require independent verification before use.

## F. Architecture defaults to investigate

The research brief proposes this pragmatic starting point, still subject to the
canonical contracts:

```text
Research/backtest: Python
Product/API/dashboard: TypeScript where needed
Ledger: SQLite
Operational data: PostgreSQL only when measured needs justify it
Real-time ingestion: WebSocket + REST, event-driven services
Distribution: message queue only when measured load justifies it
Critical execution services: consider Rust or Go only after profiling
```

Do not introduce C++, FPGA, kernel bypass, Kafka, or another infrastructure layer
because it appears in the catalog. Introduce it only when a measured requirement
and an accepted contract justify the complexity.

Strategy v1 uses Docker Compose and no Kubernetes. LLM and ML work remains offline
and outside the live decision path.
