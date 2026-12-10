# FeeEngine

**Statut : contrat cible, non implémenté.** Phase 2/3 · Destination proposée : `funding_bot/execution/fees.py + data/fee_schedule.py`.
Le [SPEC](../../SPEC.md) reste canonique ; [contrat adaptateurs](../EXCHANGE_ADAPTER_CONTRACT.md), [contrat stratégique](../STRATEGY_CONTRACT_V1.md) et [index](MODULE_INDEX.md) s'appliquent. Les valeurs non calibrées sont bloquantes pour l'activation correspondante ; les exemples ne sont pas des seuils de production.

## Purpose
Résoudre les coûts prévisionnels et deltas réels de frais par compte/venue/produit/temps.
## Responsibilities
Historiser tiers maker/taker, VIP, promotions, rebates, discounts et fee asset ; calculer quote de frais pour chaque jambe et rapprochement réel.
## Non-responsibilities
Ne marche pas le carnet, n'estime pas slippage, ne suppose pas discount/BNB, ne fixe pas prix de marché.
## Inputs
InstrumentKey, account/profile, FeeSchedule avec effective_from et source, notional/qty, side/order role, expected liquidity role, fee asset balances/FX, fill actual.
## Outputs
FeeQuote {fee_schedule_id,expected_fee_amount,currency,usd_value,role,quality,as_of}, FeeAssetDelta, realized_fee cashflow, variance/reason.
## Dependencies
InstrumentRegistry, ExchangeAdapter, CollateralEngine, Ledger, LifecycleEngine.
## State
Schedule versionné par compte/produit/instrument, tier/discount snapshot, expiry ; actual fee events par fill et asset.
## Algorithms / formulas
Pour un taux ad valorem vérifié, expected_fee_quote = abs(notional_quote)*rate_effective ; signe positif = coût, négatif = rebate uniquement si éligible prouvé. Si frais en base ou autre devise, appliquer convention exacte venue et convertir FX as-of ; débit base réduit quantité spot utilisable. Ne pas supposer rate maker sur IOC : V1 baseline taker sauf preuve différente. Roundtrip = somme des 4 quotes (open spot/perp et close perp/spot) et frais supplémentaires explicitement identifiés. Ex. synthétique 1000 USD à 10 bps = 1 USD ; quatre jambes égales à 10 bps = 4 USD ; 20% remise confirmée sur toutes = 3,2 USD, sinon aucune remise présumée. Rebate inconnu = non inclus, frais nécessaires inconnus = NO_ENTRY ; pas de double soustraction si PnL net inclut déjà fees.
## Invariants
Aucun taux global/hardcodé, zéro réel distinct d'inconnu, tier historique as-of, actual fee > estimation fait l'objet d'une variance et mise à jour ; aucune clé publique.
## Failure modes
Tier/VIP change, promotion expirée, FX absent, fee asset insuffisant, quote obsolète, actual fee mismatch : reject nouvelle entrée ou reconcile, jamais considérer zéro.
## Risk interactions
Opportunity net edge inclut coûts prudents ; hedge tient compte des fees en base ; fee asset manager désactivé sauf capability/permission et bénéfice validé ; pas d'achat en STOPPING.
## Performance requirements
Lookup mémoire versionné ; refresh tier et schedule hors hot path ; latence et freshness cfg.
## Metrics
fee_quote_age, missing_fee, predicted_vs_actual_fee_bps, discounts_used, rebates_realized, fee_asset_shortfall.
## Persistence
FeeSchedule snapshots et proof, quotes liés intent/fill, cashflows signés devise d'origine, FX/version, OPS_FEE_ASSET séparé.
## Configuration
fees.source, required_freshness, fee_asset.enabled=false, caps/cooldown, conservative fallback interdit si non validé, venue-specific fee policy.
## Tests
FE-01 maker/taker 10bps ; FE-02 tier transition ; FE-03 rebate signé ; FE-04 fee base/quote/third asset ; FE-05 discount expiration ; FE-06 actual differs ; FE-07 roundtrip no double count ; FE-08 unknown tier blocks ; FE-09 fee asset OPS isolated.
## Maturity / acceptance
P2 golden fees et replay ; P3 edge cohérent ; P6 actual-vs-expected fees réconciliés par profil.
## Open calibrated parameters
Tarifs VIP, discounts, rebates, rounding, maker/taker et FX par venue/compte ; confirmer sur docs/relevés effectifs, aucune valeur d'exemple en prod.
