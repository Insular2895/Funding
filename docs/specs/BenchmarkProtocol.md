# BenchmarkProtocol

**Statut : contrat cible, non implémenté.** Phase -1/0/2/4/5/6 · Destination proposée : `funding_bot/research/benchmarks/ + tests/fixtures/`.
Le [SPEC](../../SPEC.md) reste canonique ; [contrat adaptateurs](../EXCHANGE_ADAPTER_CONTRACT.md), [contrat stratégique](../STRATEGY_CONTRACT_V1.md) et [index](MODULE_INDEX.md) s'appliquent. Les valeurs non calibrées sont bloquantes pour l'activation correspondante ; les exemples ne sont pas des seuils de production.

## Purpose
Décider KEEP/ADAPT/SKIP à partir de preuves comparables, sans transformer le bot en projet HFT.
## Responsibilities
Organiser golden tests, adapter comparisons, economic ablation, live readiness per venue, repeatable artifacts and decision gates.
## Non-responsibilities
Pas de benchmark de marché sans scope dataset validé, pas d'ordre réel, pas de prétention à des gains avant mesure ; pas de HFTBacktest/ABIDES en Funding V1.
## Inputs
Baseline proprietary minimal, candidate pinned version, approved fixtures/datasets, environment manifest (OS/arch/CPU/RAM/dependencies), config_id/seed, gate criteria preregistered.
## Outputs
benchmark_manifest.json, raw_samples.parquet, parity_results.json, gate_results.json, recommendation KEEP/ADAPT/SKIP/INSUFFICIENT_EVIDENCE, review record.
## Dependencies
Tous modules ci-dessus, CI, recorder/replay, FactorValidationEngine, PerformanceEngine ; existing SPEC/roadmap validation.
## State
Run immutable, separate synthetic/replay/paper/live authorized evidence; results tagged NOT_RUN/PASS/FAIL/INCONCLUSIVE. No hidden deletion of failed trials.
## Algorithms / formulas
B1 SDK minimal vs Nautilus adapter: identical inputs/intents/fixtures, compare p50/p95/p99, throughput, CPU, RSS, errors, LOC/interface maintenance effort and license. Warmup/repeats predetermined, include tail and variability; no network benchmark claimed from local mock. B2 FundingEngine parity: 1/2/4/8h, change schedule, late/duplicate/contradiction, mark/FX, actual cashflow. B3 execution: IOC, partial/reject/unknown, restart, delta/margin/depth, fees, no double order. B4 crowding ablation on pre-approved dataset, baseline + each factor, OOS/purged windows, net/tail/false reject/MC. B5 lifecycle/eligibility: delist, suspension, change, ambiguous, stale/reboot, no new entry. B6 performance: QuantStats vs independent metrics, 365 daily, cashflow/gaps. B7 economic multi-venue: cap entity, collateral FX/haircut, fees tiers, margin mode, capacity, same-venue isolation; fixtures at least two profiles with different units/schedule, no inference about real venue support. B8 admission: per-profile official formula and docs, SDK compatibility, legal/technical rights, SBOM, sandbox/paper >=48h, crash/recovery and actual-reconciliation evidence, explicit approval before live. Measure critical invariants 100% in test suite, no unexplained ledger differences/duplicate orders/illegal cap violations. Non-critical tolerances/cost/utility gates cfg preregistered; no demonstrated advantage => SKIP; lacking data => INCONCLUSIVE. Golden numerical tests are not package benchmarks.
## Invariants
Same fixture/seed/hardware/version; record confounders; no threshold chosen after holdout; mandatory safety invariants not traded for speed/profit; no use of prod credentials in benchmark artifacts.
## Failure modes
Missing fixture/unsupported arch/licence, failed dependency, non-reproducible result, insufficient data => NOT_RUN/INCONCLUSIVE/FAIL; document reason and avoid adoption. No fake measurement.
## Risk interactions
Risk gates are non-compensatory ; user approval required for scope and live admission, paper minimum not evidence of profitable strategy.
## Performance requirements
Time/compute budgets per experiment predeclared, fail-fast on critical errors, repeat only with reason, no microsecond target unless proven necessary.
## Metrics
test_pass_count, critical_fail_count, latency distribution, memory/CPU, parity_error, OOS_net_delta, tail_risk_delta, maintenance cost, coverage and uncertainty.
## Persistence
Fixture IDs, raw outputs/checksums, code commit/package commit/license, environment, commands, timing, trial ledger, gate config, reviewer. Synthetic fixtures may be versioned without market data; data permissions and source record required.
## Configuration
benchmark.repeat_count/warmup, machine profile, error tolerances, support/margin/cost/utility gates, experiment budget, paper min seconds 172800, dataset approval ref.
## Tests
BP-01 reproducibility same seed ; BP-02 injected invariant failure => reject ; BP-03 unsupported dependency => NOT_RUN ; BP-04 data scope absent => blocked ; BP-05 report negative trial ; BP-06 compare two profiles ; BP-07 paper 48h alone insufficient ; BP-08 package not installed never label PASS.
## Maturity / acceptance
Phase -1 review contracts ; P0 fixture pack ; P2 adapter/broker proof ; P4/5 research proof ; P6 explicit admission per profile. No benchmark actually executed by this documentation change.
## Open calibrated parameters
Benchmark hardware/versions, thresholds, dataset scope, first profile and measured benefit ; all to validate.
