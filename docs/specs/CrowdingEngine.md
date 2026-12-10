# CrowdingEngine

**Statut : contrat cible, non implémenté.** Phase 1/4/5 · Destination proposée : `funding_bot/features/crowding.py + scores/crowding_score.py`.
Le [SPEC](../../SPEC.md) reste canonique ; [contrat adaptateurs](../EXCHANGE_ADAPTER_CONTRACT.md), [contrat stratégique](../STRATEGY_CONTRACT_V1.md) et [index](MODULE_INDEX.md) s'appliquent. Les valeurs non calibrées sont bloquantes pour l'activation correspondante ; les exemples ne sont pas des seuils de production.

## Purpose
Détecter le risque structurel susceptible de transformer un funding brut élevé en mauvais carry net.
## Responsibilities
Adapter les idées Godzilla Trap Screener : facteurs unitaires, data quality, shadow/ablation, règles déterministes seulement après validation.
## Non-responsibilities
Ne reprend pas les seuils Godzilla, ne prétend pas prédire un squeeze, ne fait pas d'IA live, ne remplace ni C0 ni hard gates, ne crée pas de stratégie nouvelle.
## Inputs
OI notional/units et source, cap circulante avec identifiant exact, volumes spot/perp de même venue et fenêtre, listing date, FundingRateObservation + schedule, FX, available_ts et quality.
## Outputs
CrowdingFeatures {oi_to_circulating_mcap,perp_to_spot_quote_volume,listing_age_days,funding_apr_normalized,circulating_mcap_usd,quality}; après promotion CrowdingAssessment {policy_version,score?,size_cap_multiplier,entry_recommendation,reasons}.
## Dependencies
InstrumentRegistry, FundingEngine, CollateralEngine, LifecycleEngine, MarketFilter, RiskEngine ; FactorValidationEngine offline.
## State
Modes OFF (default live), SHADOW (calc/log, aucun effet décisionnel), ENFORCED (uniquement policy validée/versionnée). Rolling histories par instrument/venue ; config immutable par run.
## Algorithms / formulas
OI_ratio=OI notionnel USD normalisé / cap circulante USD as-of ; documenter périmètre OI (une venue ou agrégé, jamais mélange ni somme double) ; denom>0. PerpSpot=volume perp quote USD / volume spot quote USD (même fenêtre et venue, conversion FX cohérente) ; zéro volume spot prouvé => invalid/no tradable spot, donnée absente => UNKNOWN distinct. Age=(t-listing_ts)/86400, listing_date connue à t ; APR selon FundingEngine (pas 3*365 imposé). Cap circulante via identifiant approuvé et provenance as-of, jamais ticker collision ou cap actuelle sur passé. Godzilla source trap_screener.py lignes 106–112 (OI zéro sur exception à corriger), 115–147 (ticker collision), 169–186 (seuils non validés), 222–246 (annualisation/multiplicateur). Tester facteurs séparés, combinaison seulement si gain marginal.

Exemple fictif A: APR18%, OI/cap0,12, perp/spot3x, âge4ans ; B: APR180%, OI/cap1,40, perp/spot45x, âge25j. B déclenche examen, pas exclusion chiffrée automatique. Policy candidate après validation : map facteurs/qualité vers ALLOW / REDUCE / BLOCK, multiplier dans [0,1] fixé cfg ; BLOCK implique 0, REDUCE strictement <1, ALLOW ne peut augmenter au-delà de caps. RiskEngine décide. Évaluer bénéfice (net, incidents, tail) et faux rejets ; un score élevé n'est jamais preuve de squeeze. Si ENFORCED nécessite facteur et donnée inconnue -> no entry/quality reason selon contrat ; SHADOW n'altère aucune décision. Exit/repair si exposition existante uniquement via RiskEngine et policy spécifique validée, pas sur seul seuil candidat.
## Invariants
Point-in-time, aucune valeur manquante assimilée à zéro ; pas de seuil hardcodé, pas de composite avant validation ; aucune modification C0 reason unique ; policy non promue = aucune influence live.
## Failure modes
Ticker collision, OI unités invalides, cap absente, 0 denominator, volumes non comparables, schedule inconnu, listing future : quality reason, pas de score rassurant. Drift policy -> disable/review selon procédure, ne pas relâcher safety existante.
## Risk interactions
MarketFilter C0 conserve priorité ; crowding ne peut que restreindre le sizing/entrée après promotion, jamais autoriser à lui seul. Safety gates d'univers restent hard.
## Performance requirements
Features O(n) par batch, cap provider cache TTL cfg hors hot path ; pas de requête externe par ordre ; mesurer CPU/latence et missingness.
## Metrics
factor_missing_rate, crowding_distribution, candidate_block/reduce_count, false_reject_cost, tail_incidents, OOS marginal utility, drift.
## Persistence
Raw data/identity/FX/schedule versions, factors parquet, shadow vs baseline decisions, policy promotion evidence, reason codes.
## Configuration
crowding.mode, data_required_by_mode, OI scope, volume_window, freshness, thresholds/bins/weights, size mapping, approved_policy_id ; OFF default, null interdit en ENFORCED.
## Tests
CW-01 OI/cap 12/100=0,12 ; CW-02 perp/spot 45/1=45 ; CW-03 1h APR vs 8h ; CW-04 ticker collision/lot ; CW-05 missing !=0 ; CW-06 shadow outputs identical decisions ; CW-07 A/B scenario no arbitrary gate ; CW-08 ENFORCED size cap and C0 preserved ; CW-09 point-in-time delisted assets ; CW-10 ablation/OOS.
## Maturity / acceptance
P1 shadow feature contracts ; P4 ablation ; P5 promotion only if predefined OOS and risk gates pass ; P6 deterministic config + approved policy or remain OFF.
## Open calibrated parameters
Seuils, factor weights, coverage, scope OI, false rejection budget, intervention sur sortie et size cap : à calibrer/valider, pas de copie des seuils de Godzilla.
