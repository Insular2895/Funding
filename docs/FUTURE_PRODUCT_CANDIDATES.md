# Future Product Candidates

Status: `draft_to_validate`

This note preserves two product directions extracted from the research brief. They
are intentionally separate from Funding Bot Strategy v1 and are not roadmap
commitments.

## Candidate 1 - Statistical Arbitrage Intelligence

Purpose:

- discover and rank potentially stable pairs or baskets;
- test cointegration, spread stationarity, half-life, and anomaly signals;
- monitor out-of-sample stability, capacity, crowding, and strategy decay.

Possible outputs:

- pair and basket scanner;
- cointegration and stability score;
- z-score/anomaly engine;
- walk-forward validation and decay monitor.

Primary risks:

- false discovery and multiple testing;
- unstable relationships and regime breaks;
- costs or borrow constraints erasing paper edge;
- data snooping, survivorship bias, and crowded signals.

## Candidate 2 - Intermarket and Lead-Lag Intelligence

Purpose:

- map economically plausible cross-asset relationships;
- detect correlation breakdowns, lead-lag behavior, and macro anomalies;
- distinguish descriptive relationships from executable signals.

Possible outputs:

- correlation and inverse-relation maps;
- lead-lag and relationship-break scanner;
- macro event and regime monitor;
- research dashboard for candidate signals.

Primary risks:

- spurious correlations and unstable lag selection;
- timestamp, market-hours, and latency mismatches;
- narrative overfitting;
- an observed relationship being too slow, crowded, or costly to trade.

## Shared boundary

These candidates may reuse research, data-quality, backtesting, observability, and
risk concepts. They must not reuse Strategy v1 decisions blindly or enter the
Funding Bot runtime until separately specified and explicitly validated.
