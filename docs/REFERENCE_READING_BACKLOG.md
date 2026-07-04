---
status: source_leads_not_individually_validated
source_class: user_source
received: 2026-07-04
source_sha256: 9e444accbdbc2a70069d2e956760e5d1053f24e497cebd219ca8e756335a0143
freshness_status: date_unverified
---

# Reference Reading Backlog

Every entry is a `discovery_lead` until title, author, edition, publication date,
method, and applicability are checked. Sources older than five years require an
applicability review. Current official documentation controls changing facts.

## Market microstructure and execution

- Trading and Exchanges — Larry Harris
- Market Microstructure Theory — Maureen O'Hara
- Algorithmic and High-Frequency Trading — Cartea, Jaimungal, and Penalva
- High-Frequency Trading — Irene Aldridge

## Algorithmic trading and system design

- Algorithmic Trading — Ernest Chan
- Quantitative Trading — Ernest Chan
- Trading Systems and Methods — Perry Kaufman
- Building Winning Algorithmic Trading Systems — Kevin Davey
- The Evaluation and Optimization of Trading Strategies — Robert Pardo
- Testing and Tuning Market Trading Systems — Timothy Masters
- Permutation and Randomization Tests — Timothy Masters
- The Elements of Quantitative Investing — Giuseppe A. Paleologo

## Futures, funding, and portfolio construction

- A Complete Guide to the Futures Market — Jack Schwager
- Advanced Futures Trading Strategies — Robert Carver
- Systematic Trading — Robert Carver
- Options, Futures, and Other Derivatives — John Hull
- Perpetual Futures Pricing — Ackerer, Jermann, and Hofstetter
- Funding Rate Mechanism in Perpetual Futures — Zhang
- Crypto Carry — BIS research
- Active Portfolio Management — Grinold and Kahn
- Adaptive Markets — Andrew Lo

## Backtesting, statistics, and simulation

- Advances in Financial Machine Learning — Marcos López de Prado
- Machine Learning for Asset Managers — Marcos López de Prado
- Backtest-overfitting papers — Bailey and López de Prado
- Evidence-Based Technical Analysis — David Aronson
- All of Statistics — Larry Wasserman
- Statistical Inference — Casella and Berger
- Monte Carlo Methods in Financial Engineering — Paul Glasserman
- The Improbability Principle — David J. Hand
- Probability Theory: The Logic of Science — E. T. Jaynes
- Time Series Analysis — James Hamilton
- Forecasting: Principles and Practice — Hyndman and Athanasopoulos
- Convex Optimization — Boyd and Vandenberghe
- Numerical Optimization — Nocedal and Wright

## Risk

- Quantitative Risk Management — McNeil, Frey, and Embrechts
- Value at Risk — Philippe Jorion
- The Essentials of Risk Management — Crouhy, Galai, and Mark
- The Failure of Risk Management — Douglas Hubbard
- Against the Gods — Peter Bernstein
- Financial Risk Management for Dummies — Aaron Brown

## Options context

- Option Volatility and Pricing — Sheldon Natenberg
- Volatility Trading — Euan Sinclair
- Positional Option Trading — Euan Sinclair
- Dynamic Hedging — Nassim Nicholas Taleb
- FX Options and Structured Products — Uwe Wystup

## Machine learning and information

- Machine Learning for Algorithmic Trading — Stefan Jansen
- Hands-On Machine Learning — Aurélien Géron
- Pattern Recognition and Machine Learning — Christopher Bishop
- Elements of Information Theory — Cover and Thomas
- selected information-theory papers — Claude Shannon
- Statistical Arbitrage — Andrew Pole

## Software, data, and operations

- Designing Data-Intensive Applications — Martin Kleppmann
- Clean Architecture — Robert C. Martin
- Refactoring — Martin Fowler
- Domain-Driven Design — Eric Evans
- Release It! — Michael Nygard
- Site Reliability Engineering — Google
- Python for Algorithmic Trading — Yves Hilpisch
- Python for Finance — Yves Hilpisch
- Effective Python — Brett Slatkin
- Fluent Python — Luciano Ramalho
- C++ Software Design — Klaus Iglberger
- Effective Modern C++ — Scott Meyers
- Operating Systems: Three Easy Pieces
- The Craft of Research — Booth and collaborators
- Research Methods for Business Students — Saunders and collaborators

## Current documentation and practitioner leads

- Binance, Bybit, OKX, Hyperliquid, Deribit, Kraken, and CCXT documentation
- Docker, PostgreSQL, Redis, Prometheus, Grafana, GitHub Actions, and FastAPI docs
- Paradigm, Wintermute Research, Jane Street Tech Blog, Citadel Securities,
  Hudson River Trading, and Two Sigma publications

## Data-vendor leads

- Coinalyze
- Coinglass
- Laevitas
- Kaiko
- Amberdata
- CryptoQuant
- Glassnode

Vendor data must be checked for coverage, survivorship, corrections, timestamp
semantics, licensing, cost, and reproducibility before use.

## Open-source implementation references

- Freqtrade
- Backtrader
- VectorBT
- Zipline Reloaded
- Qlib
- OpenBB
- hftbacktest
- CCXT examples
- gs-quant
- QuantConnect Lean

## Activation record

Each reviewed entry records:

```text
identity_status
edition_or_version
publication_or_revision_date
age_bucket
chapters_or_sections_reviewed
claims_used
contradicting_evidence
implementation_impact
validation_status
```
