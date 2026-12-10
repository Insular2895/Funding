# HedgeEngine

**Statut : contrat cible, non implémenté.** Phase 2/3 · Destination proposée : `funding_bot/execution/hedge.py + risk/hedge_guard.py`.
Le [SPEC](../../SPEC.md) reste canonique ; [contrat adaptateurs](../EXCHANGE_ADAPTER_CONTRACT.md), [contrat stratégique](../STRATEGY_CONTRACT_V1.md) et [index](MODULE_INDEX.md) s'appliquent. Les valeurs non calibrées sont bloquantes pour l'activation correspondante ; les exemples ne sont pas des seuils de production.

## Purpose
Maintain paired spot/linear-perp exposure, with normalized underlying delta and bounded recovery.
## Responsibilities
Compute quantities from actual fills incl base fees, residual delta and basis ; coordinate existing sequential IOC and repair/unwind; distinguish notional diagnostics.
## Non-responsibilities
Ne choisit pas opportunités, ne place pas perp long directionnel, ne suppose pas atomique, ne remplace pas RiskEngine ni ledger.
## Inputs
Actual spot inventory, signed perp contracts, multiplier, price/FX, fees by asset, liquidity capacity, margin assessment, linked intent, reservations, cfg.
## Outputs
HedgeAssessment {spot_base,perp_signed_base,hedge_ratio_base_units,residual_delta_base,residual_delta_usd,hedge_ratio_notional,basis,quality}; HedgeRepairIntent with capped qty, reason, deadline.
## Dependencies
InstrumentRegistry, FeeEngine, LiquidityEngine, MarginAndLiquidationEngine, ExchangeAdapter, Ledger, RiskEngine.
## State
Pair intent states from existing SPEC: intended/opening, spot_only/perp_only/notional_mismatch/unknown_fill_state/unknown_order_state, hedged, closing, repair/unwind, reconciled. Unknown state never healthy ; preserve original state machine names in implementation review.
## Algorithms / formulas
Proposed base-unit convention for linear contracts (to validate Phase -1): signed_perp_delta_base=q_signed_contracts*multiplier ; residual=spot_base+signed_perp_delta_base ; residual_usd=residual*spot_ref_usd ; hedge_ratio_base=abs(short_base)/spot_base for spot>0 ; drift_fraction=abs(residual)/target_base if target>0, pct=100*fraction. Equal dollars diagnostic: spot100/perp105, 10k each => 100 vs 95,238095, residual4,761905. Equal base reduces common price delta but basis remains; basis=(perp_ref-spot_ref)/spot_ref. Spot fee in base reduces hedgeable qty. Open spot IOC then size short on confirmed net spot base, cap on margin/liquidity; if partial short, repair or unwind within cfg SLA with protection. Close perp reduce-only if supported then sell only released confirmed spot, do not overclose. Timeout unknown -> reconcile before retry, reserve capital; STOPPING per existing safety contract if unresolved. Legacy notionals and thresholds not silently reinterpreted; migrate after approval.
## Invariants
No intentional naked leg, no arbitrary reverse position, no overhedge beyond step policy, no future fill, no risk increase in recovery except narrowly authorized hedge repair reducing residual and satisfying caps. C0 and kill rules unchanged; safety exits bypass min-hold.
## Failure modes
Partial fills, base fee, quantity rounding dust, stale prices, unknown orders, margin shortfall, slippage breach : repair/unwind or escalate; unknown != zero, no blind resubmit.
## Risk interactions
RiskEngine decides permission and escalation; counterparty/margin/liquidity caps checked before every leg; hedge repair cannot become speculative.
## Performance requirements
Measure unhedged duration p50/p95/p99 and residual delta, not microsecond optimization; deadline cfg per profile.
## Metrics
residual_delta_usd, hedge_drift, basis, mismatch_duration, repair_cost, unknown_order_age, orphan_leg_count.
## Persistence
Intents, linked fills/fees, residual snapshots, repair reasons, terminal proofs and ledger reconciliation.
## Configuration
strategy.hedge_metric proposed base_units, target 1.0, warn/hard drift (explicit unit), max mismatch/unknown durations, repair policy, dust cap ; old thresholds require review.
## Tests
HE-01 notional mismatch example ; HE-02 multiplier ; HE-03 spot fee base ; HE-04 partial short ; HE-05 unknown submit/reboot ; HE-06 close partial/no overclose ; HE-07 dust/min notional ; HE-08 basis persists equal base ; HE-09 safety override min-hold ; HE-10 fraction vs percent migration.
## Maturity / acceptance
P2 paper repair and ledger, P3 economic hedge convention approved, P6 per-venue exact fills and actual reconciliation.
## Open calibrated parameters
Base-unit convention approval, thresholds and rounding/dust policy, margin interaction and repair deadlines ; no silent migration.
