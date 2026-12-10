# MarginAndLiquidationEngine

**Statut : contrat cible, non implémenté.** Phase 2/3/6 · Destination proposée : `funding_bot/risk/margin.py`.
Le [SPEC](../../SPEC.md) reste canonique ; [contrat adaptateurs](../EXCHANGE_ADAPTER_CONTRACT.md), [contrat stratégique](../STRATEGY_CONTRACT_V1.md) et [index](MODULE_INDEX.md) s'appliquent. Les valeurs non calibrées sont bloquantes pour l'activation correspondante ; les exemples ne sont pas des seuils de production.

## Purpose
Prévenir sous-marge et liquidation en tenant compte des conventions spécifiques au compte/exchange.
## Responsibilities
Normaliser initial/maintenance margin, liquidation price, margin tiers, mode isolated/cross, buffer, stress et discrepancy ; valider marge avant ouverture et après fills.
## Non-responsibilities
Pas de formule de liquidation universelle ; pas de top-up automatique par défaut ; n'active pas cross margin sur simple disponibilité.
## Inputs
Position et mark price, actual margin account state, maintenance tiers et règles effective-dated, collateral snapshot, fee/funding forecasts, open orders/reservations, account mode.
## Outputs
MarginAssessment {mode,initial_required,maintenance_required,available,liq_price,liq_distance,stress_buffer,source,quality,permission_recommendation,reasons}.
## Dependencies
CollateralEngine, InstrumentRegistry, FeeEngine, FundingEngine, ExchangeAdapter, RiskEngine.
## State
Per-account snapshots et tiers versionnés ; isolated par position si réellement supporté, cross évalué au niveau du wallet complet ; reconciliation avant réactivation.
## Algorithms / formulas
Pour chaque venue, adapter documente formule et unités exactes de IM/MM, paliers, deduction, mark, fee/funding et liquidation/ADL ; vérifier par golden fixtures officielles/relevés. Distance short = (liq_price-mark)/mark si prix liquidation connu et mark>0 ; long = (mark-liq_price)/mark ; signed distance, <=0 critique. Cross sans prix fiable individuel : utiliser stress au niveau compte et ratio normalisé documenté (ne pas comparer ratios opposés). Stress sur mark, basis, collateral FX, funding debits, frais et paliers, recalcul margin venue. V1 isolated recommandé ; cross uniquement après preuve, validation spécifique et activation explicite. Ne pas inventer IM=notional/leverage ou prix liquidation générique si convention venue différente.
## Invariants
Marges/ratios avec unités et sens explicites ; aucun mode non vérifié en live ; mark stale ou margin unknown bloque nouvelle entrée ; aucune supposition sur liquidation; sécurité prime min-hold.
## Failure modes
Tier jump, margin ratio inverti, liquidation price absent, mode mismatch, depeg, cross contagion : NO_ENTRY ou réduction/STOPPING selon garde cfg ; si droit de fermer absent, procédure opérateur conforme.
## Risk interactions
RiskEngine seul décide permission/kill ; HedgeEngine respecte margin avant/pendant réparation ; ne jamais augmenter le risque pour récupérer un score.
## Performance requirements
Calcul par cycle sur snapshots bornés ; stress suite offline calibrée ; mesurer p95 et freshness.
## Metrics
margin_buffer, liq_distance, stressed_shortfall, margin_snapshot_age, predicted_actual_margin_error, mode_mismatch.
## Persistence
Source raw, normalized margin snapshots, tier/version, stress scenario id, decisions/reasons ; audit after fills/restarts.
## Configuration
risk.margin_mode (isolated recommandé, activation explicite), min_liq_distance, margin_ratio thresholds avec convention, min_available_buffer, stress scenarios, max leverage ; null bloque.
## Tests
MA-01 short/long distance ; MA-02 changement palier ; MA-03 fee/funding débit ; MA-04 cross wallet stress ; MA-05 isolated contamination ; MA-06 stale mark/marge ; MA-07 mode mismatch ; MA-08 near-liquidation bypass min-hold ; MA-09 fixture de formule venue vs API.
## Maturity / acceptance
P2 paper stress, P3 pretrade gates, P6 admission live avec fixtures exactes/compte/reconciliation.
## Open calibrated parameters
Formules et paliers par venue, règles ADL/liquidation, seuils et stress ; impossible de valider avant sélection d'un profil.
