# FactorValidationEngine

**Statut : contrat cible, non implémenté.** Phase 4/5 · Destination proposée : `funding_bot/research/factors/`.
Le [SPEC](../../SPEC.md) reste canonique ; [contrat adaptateurs](../EXCHANGE_ADAPTER_CONTRACT.md), [contrat stratégique](../STRATEGY_CONTRACT_V1.md) et [index](MODULE_INDEX.md) s'appliquent. Les valeurs non calibrées sont bloquantes pour l'activation correspondante ; les exemples ne sont pas des seuils de production.

## Purpose
Déterminer quels facteurs améliorent réellement le carry net ou réduisent les risques, puis écarter les autres.
## Responsibilities
Labels économiques, IC Spearman, quantiles, turnover, rank autocorr, ablation, train/calibration/holdout, block bootstrap/MC et promotion policy versionnée.
## Non-responsibilities
Pas d'IA/ML live, pas de rendement futur de spot comme cible, pas de suppression de hard safety gate, pas de réutilisation holdout comme train.
## Inputs
Frozen approved datasets, features as-of, baseline and candidate config_ids, simulated cashflows/trades including opportunities rejected by candidate where baseline can evaluate, horizon H, risk labels, venue/asset/regime.
## Outputs
economic_labels.parquet, factor_utility.parquet, ablation_results.parquet, gate_results.json, manifests, decision KEEP/SKIP/INSUFFICIENT_EVIDENCE et candidate policy id.
## Dependencies
FundingEngine, CrowdingEngine, LiquidityEngine, HedgeEngine, PerformanceEngine, replay/paper, existing calibration/validation §14.
## State
Dataset and split immutable, label_start/end/available_ts, experiment registry, train-only fit, holdout sealed, experiment count and failed tests recorded.
## Algorithms / formulas
Y=(funding signed + realized spot PnL + perp PnL - actual costs + signed FX/other cashflows without double counting)/capital_mobilized>0 ; specify capital definition and H, include mark-to-market exit for comparable simulations and tag estimates. Risk labels: margin breach, mismatch, stress loss, false rejection opportunity cost. IC_t = Spearman(feature_t, Y_t,H) across comparable assets where adequate N/ties; BTC/ETH only -> temporal within-asset diagnostics, no quintile inference. Quantiles fit on train and evaluated OOS, mean absolute returns (demeaned=False), Qhigh-Qlow with uncertainty, turnover and rank autocorr. Purge train labels overlapping test, embargo configured before run ; no forward fill hiding gaps and no full-sample outlier filter. Alphalens Reloaded source performance.py L38–88, 90+, 483–610, 613–655, 658+; utils.py L227–325 compute_forward_returns not suitable (price returns, forward fill, lookahead filter) ; use custom labels. Baseline simple carry + hard gates, one feature at a time then combinations only if incremental utility; all variants same datasets/fees/splits and stress. Multiple comparisons accounted for; CI block bootstrap. KEEP only if pre-registered economic OR safety objective and all risk gates pass, robust across periods/regimes/venues; no gains proven => SKIP or INSUFFICIENT_EVIDENCE. Promotion after explicit review, separate cfg/policy commit.
## Invariants
Dataset scope approved before download/campaign (SPEC §2.4), no future data at decision time, no arbitrary drops, record missingness, no threshold from screenshot, keep negative tail. Live behavior independent of research package.
## Failure modes
Insufficient universe/data, overlapping labels, leakage, excessive missingness, multiple-testing false discovery, OOS degradation => invalid or inconclusive, no promotion.
## Risk interactions
RiskEngine retains hard gates; safety factor tested on incident reduction and false rejection cost, not IC alone. No effect on live until validated config.
## Performance requirements
Offline bounded batch runs, reproducible seeds, same benchmark hardware, stop expensive trials on pre-defined futility, avoid redundant package.
## Metrics
IC mean/distribution, net delta PnL, worst year/regime, drawdown, tail loss, turnover, false rejects, support counts and uncertainty, experiment count.
## Persistence
Parquet + config_id/dataset hashes/commit/seed/label spec/splits/trial log/gates.json; reproducible manifest, never overwrite results.
## Configuration
research.horizons, split policy, purge/embargo, min_support, bootstrap blocks, multiple testing policy, promotion metrics/tolerances cfg-only.
## Tests
FV-01 synthetic ranks gross vs net reversal ; FV-02 label cashflow exact ; FV-03 no future available_ts ; FV-04 purge/embargo ; FV-05 BTC/ETH insufficient cross-section ; FV-06 missing/tail retained ; FV-07 shadow identical live ; FV-08 holdout locked ; FV-09 reproducibility ; FV-10 reject factor with no gain.
## Maturity / acceptance
P4 labels and diagnostic parity, P5 reproducible OOS/MC and approved promotion evidence ; no package installed by spec.
## Open calibrated parameters
Dataset scope, label horizon, support size, statistical thresholds, false-rejection budget and gate values require validation before campaign.
