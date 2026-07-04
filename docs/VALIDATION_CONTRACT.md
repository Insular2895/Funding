# Validation Contract

Status: `phase_minus_one_contract`
Last reviewed: 2026-07-04

## Principle

Validation tries to falsify the strategy. It does not optimize a pretty equity
curve. Backtest, replay, paper, testnet, and live use the same decision and risk
pipeline; only clock, data, execution, and account ports change.

## Dataset manifest

Every frozen dataset records:

```text
dataset_id
venue and legal entity
spot and perpetual identifiers
contract and collateral type
first and last timestamp
expected and observed funding events
missing and excluded intervals
endpoints, parameters, and pagination
schema version
builder commit
file checksums
known survivorship and delisting limits
license and storage location
```

Backtests never read mutable live APIs directly.

## Time and information controls

- Decisions see only values available at decision time.
- Exchange event time and local receive time remain separate.
- Funding is a discrete event, not a candle.
- Predictions are stored separately from settled rates.
- Cross-symbol streams use one deterministic global order.
- Corrected data cannot silently replace the original frozen dataset.

## Cost model

Every run includes:

- entry and exit fees for both legs;
- spread and depth-aware slippage;
- missed and partial fills;
- rebalance cost;
- basis movement;
- funding flips and missed settlements;
- latency;
- market impact/capacity;
- collateral and capital cost;
- safety buffer.

Missing costs invalidate the run.

## Bias controls

Required reviews:

- lookahead;
- survivorship and delisted instruments;
- multiple testing and researcher degrees of freedom;
- missing data and venue outages;
- stale books and timestamp alignment;
- fee-tier assumptions;
- symbol-selection leakage;
- post-event rule changes.

## More-than-five-year claim

`tested_over_5y` requires more than five effective calendar years after quality
exclusions for the same defined strategy and compatible market mechanism.

A younger venue may be paper-tested but is marked
`insufficient_history_for_5y_claim`. Histories from unrelated venues are not
stitched together silently.

## Required evaluation

- calendar-year and rolling-window reports;
- expanding and rolling walk-forward;
- untouched out-of-sample;
- bull, bear, sideways, high-volatility, deleveraging, and funding-compression
  regimes;
- bootstrap and Monte Carlo by trade and time block;
- parameter sensitivity and selection stability;
- multi-capital and capacity tests;
- stress fees, slippage, latency, gaps, funding, basis, margin, stablecoin, and
  liquidation assumptions.

## Pass/fail gates

All numerical gates are explicit, versioned, cfg-only, and fixed before evaluating
the candidate set. A missing gate makes the validation run invalid.

At minimum gates cover:

- maximum drawdown;
- net edge after all costs;
- hedge error and unhedged-notional duration;
- liquidation-distance policy;
- data coverage;
- parameter stability;
- out-of-sample degradation;
- stress survival;
- capacity at the tested capital.

This contract deliberately defines categories, not unvalidated numbers.

## Per-venue certification

Statuses:

```text
research_only
replay_validated
paper_in_progress
paper_certified
testnet_validated
live_candidate
live_validated
suspended
```

Certification path:

```text
official docs
-> capability map
-> adapter contract tests
-> historical replay
-> live-data shadow
-> live-data paper
-> restart/outage drills
-> reconciliation report
-> paper review
-> representative testnet when available
-> legal/product/account eligibility
-> explicit live decision
-> micro-live
```

Certification never transfers from one venue to another.

## Paper requirements

Paper evidence must cover:

- multiple funding cycles;
- normal and stressed spreads;
- partial, missed, and rejected fills;
- funding change near settlement;
- stale/missing data;
- disconnects and rate limits;
- restart with open simulated positions;
- duplicate-order prevention;
- target-versus-actual hedge;
- repair and unwind;
- fee, funding, PnL, position, and balance reconciliation;
- deliberate no-trade cases.

Paper fills use an explicit conservative model based on observable data. Touching
the best bid or ask does not guarantee a fill.

## Allowed conclusions

- `failed`
- `insufficient_data`
- `historically_robust_under_tested_conditions`
- `paper_candidate`

Disallowed:

```text
profitable historically => safe, validated live, or profitable in the future
```

## Live gate

Live requires a dated record for residency, operating entity, exact spot and
derivative products, API automation, account type, current authorization, terms,
tax/reporting requirements, and source URLs.

Unknown, expired, ambiguous, or regionally blocked eligibility fails closed.
