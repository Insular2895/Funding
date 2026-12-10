# LiquidityEngine

**Statut : contrat cible, non implémenté.** Phase 1/2/3 · Destination proposée : `funding_bot/features/microstructure.py + execution/slippage_model.py`.
Le [SPEC](../../SPEC.md) reste canonique ; [contrat adaptateurs](../EXCHANGE_ADAPTER_CONTRACT.md), [contrat stratégique](../STRATEGY_CONTRACT_V1.md) et [index](MODULE_INDEX.md) s'appliquent. Les valeurs non calibrées sont bloquantes pour l'activation correspondante ; les exemples ne sont pas des seuils de production.

## Purpose
Évaluer taille réellement exécutable et coût de liquidité pour les quatre jambes, sans HFT.
## Responsibilities
Utiliser bid/ask, profondeur L2 si disponible, spread, turnover et slippage ; fournir estimation prudente, prix IOC et capacité.
## Non-responsibilities
Ne promet pas fill sur snapshot, ne reconstruit pas file maker HFT, ne décide pas allocation, ne mélange pas fee et slippage.
## Inputs
Orderbook snapshots/timestamps des deux instruments, normalized units, target size, reference price, tick/step, IOC cap, volume et staleness, fees separately.
## Outputs
LiquidityQuote {side,qty_requested,qty_executable,vwap,reference_price,slippage_bps,slippage_usd,limit_price,quality,capacity,source}.
## Dependencies
InstrumentRegistry, ExchangeAdapter, FeeEngine, HedgeEngine, RiskEngine.
## State
Snapshot immutable par instrument, sequence/gap/quality ; paper calibration parameter versions ; depth unavailable != infinite liquidity.
## Algorithms / formulas
Walk book: buy consomme asks croissants <= prix max, sell bids décroissants >= prix min ; q_i=min(remaining, level_qty), VWAP=sum(q_i*p_i)/sum(q_i). Buy slippage bps=(VWAP-ref)/ref*1e4 ; sell=(ref-VWAP)/ref*1e4. Définir ref (mid ou executable touch) et ne pas ajouter spread deux fois. Ex. buy 4 unités, asks 100x2 et 101x3, cap 101 => 4 remplies simulées, VWAP=100,5 ; cap 100 => 2 seulement. Capacity paire = min des capacités normalisées spot/perp et contraintes de risque/collatéral, intégrer stress de profondeur sortie (pas de carnet futur). Si L2 absent : proxy explicite calibré pour recherche/paper uniquement ; live si preuve suffisante selon gate et source, sinon no-entry. Backtest minute ne prétend pas simuler les ms ; stress latence et partial fills.
## Invariants
Pas de book futur, pas de fill garanti, timestamps as-of, même unité/quote FX, pas de prix hors cap ; proxy taggé ; coût de slippage réalisé via prix effectifs ne pas soustraire deux fois.
## Failure modes
Book vide/stale/crossed/gap, profondeur insuffisante, spread large, proxy invalide : no entry/size cap selon cfg, repair si position existante.
## Risk interactions
Allocator ne dépasse pas capacity, FeeEngine séparé ; HedgeEngine gère mismatch ; RiskEngine tranche ; garde C0 intacte.
## Performance requirements
Walk borné à profondeur nécessaire, snapshot local ; mesurer replay throughput et p95 ; pas de HFTBacktest V1.
## Metrics
spread_bps, available_depth, estimated/actual_slippage_error, partial_fill_rate, stale_books, liquidity_capacity.
## Persistence
Book/proxy version, quotes et ref price, selected levels/hash, fills et calibration fixtures.
## Configuration
universe.max_spread/slippage_bps, min_volume, depth_stress, max_book_age, allowed_proxy, qty caps ; calibrer.
## Tests
LI-01 VWAP 100,5 ; LI-02 cap 100 partial ; LI-03 sell mirror ; LI-04 stale/gap ; LI-05 multiplier/FX ; LI-06 no L2 proxy degraded ; LI-07 pair capacity min ; LI-08 slippage no double count.
## Maturity / acceptance
P1 filters, P2 paper partial fill and cap, P3 capacity and edge, P6 validate with observed data per venue.
## Open calibrated parameters
Reference convention, depth/staleness, haircut, calibration sample, size limit ; no threshold hardcoded.
