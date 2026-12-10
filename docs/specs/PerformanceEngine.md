# PerformanceEngine

**Statut : contrat cible, non implémenté.** Phase 4/5 · Destination proposée : `funding_bot/research/reporting.py`.
Le [SPEC](../../SPEC.md) reste canonique ; [contrat adaptateurs](../EXCHANGE_ADAPTER_CONTRACT.md), [contrat stratégique](../STRATEGY_CONTRACT_V1.md) et [index](MODULE_INDEX.md) s'appliquent. Les valeurs non calibrées sont bloquantes pour l'activation correspondante ; les exemples ne sont pas des seuils de production.

## Purpose
Comparer résultats nets, risque et captation du carry par venue, actif, année, régime, stratégie et configuration.
## Responsibilities
Produire métriques depuis ledger/equity vérifiés, QuantStats offline optionnel/retenu pour reporting, contrôle des conventions et des agrégations.
## Non-responsibilities
Ne reconstitue pas PnL depuis taux indicatif, ne devient pas ledger, ne compare pas comptes sans FX/cashflow method, ne promet pas performance future.
## Inputs
Trade/settlement/fee ledger, equity snapshots par compte/venue, external cashflows, FX, benchmark/reference optional, config_id, dataset/run metadata, period and grouping.
## Outputs
Existing trades/equity_curve/drawdown/per_year_per_asset parquet (backward-compatible view si agrégation explicite) + performance_by_venue_asset_period.parquet, cashflow_adjusted_returns.parquet, metrics manifest and optional QuantStats HTML.
## Dependencies
Ledger, CollateralEngine, FundingEngine, FeeEngine, FactorValidationEngine (consumes same metrics; no cyclic runtime dependency).
## State
Immutable report runs, daily UTC boundaries, as-of FX, cashflow convention documented and reconciled, grouping grain explicit.
## Algorithms / formulas
Net PnL = signed funding + spot/perp PnL - fees - other realized costs + signed FX cashflows per ledger, never subtract slippage again when embedded in executed price. Equity total separates external deposits/withdrawals from returns ; exact subperiod time-weighted method when timestamps/valuations available, otherwise tagged approximate method no silent interpolation. r_d from cashflow-adjusted equity; cumulative wealth product(1+r); DD=W/peak-1, maxDD magnitude max(1-W/peak). Vol=std(r_d)*sqrt(365) for complete daily UTC crypto series; Sharpe=(mean(r_d-rf_d)/std(r_d-rf_d))*sqrt(365) where rf convention explicit and std>0 ; null for insufficient support/zero std. Profit factor=sum positive trade pnl / abs(sum negative), if zero denominator explicit undefined/infinite status, never silently zero. Sortino, Calmar, turnover, worst year/regime, funding capture actual/expected with positive denominator, ROI on mobilized capital definition. 1% daily vol -> 15,8745% using 252 vs 19,1050% using 365. QuantStats adapter must pass returns not cumulative PnL and verify annualization API; compare independent calculations with tolerance. Source [quantstats](https://github.com/Insular2895/quantstats), [audit](../RESEARCH_INTEGRATION_AUDIT.md).
## Invariants
Do not sum ratios or average unequal capital returns blindly ; no double count across venue/asset aggregation ; cashflows and FX verified ; complete periods or explicit gaps; cfg_id required ; reporting cannot authorize trades.
## Failure modes
Missing ledger/FX, cashflows unclassified, zero capital, period gaps, reconciliation diff, annualization mismatch => report invalid/metric undefined with reason; do not hide NaN.
## Risk interactions
Risk gates use authoritative calculated metrics, not HTML; report tail losses and costs even if unfavorable. No live QuantStats dependency.
## Performance requirements
Offline batch, reproducible and scalable on Parquet; compare output schema/version, no dashboard required.
## Metrics
report_coverage, reconciliation_error, metric_parity_error, missing_days, annualization_factor, per venue gross/net/costs/DD/turnover.
## Persistence
Parquet grains: (run_id,config_id,venue_id,account_scope,asset_id,period_start,period_end,strategy_version,regime_id,capital_scenario,metric_version). Portfolio rows explicit scope, no sum of overlapping groups ; manifest includes currency/frequency/FX/cashflow policy.
## Configuration
reporting.frequency, annualization (365 if complete daily crypto), risk_free, cashflow_policy, metric_tolerance, grouping, library version, html optional.
## Tests
PE-01 cashflow deposit no profit ; PE-02 known DD ; PE-03 252/365 ; PE-04 zero std/zero losses ; PE-05 fees/slippage no double count ; PE-06 multi-venue FX and no duplicate aggregation ; PE-07 missing day ; PE-08 QuantStats parity ; PE-09 invalid config_id.
## Maturity / acceptance
P4 official artefacts + parity, P5 gates on OOS and MC ; only use library if correct and license-reviewed.
## Open calibrated parameters
Exact daily valuation/cashflow method, capital denominator, risk-free series, metric tolerances, QuantStats version/API ; no reporting approximation used as proof.
