# FundingEngine

**Statut : contrat cible, non implémenté.** Phase 0/2/3 · Destination proposée : `funding_bot/features/funding.py + execution/funding_settlement.py`.
Le [SPEC](../../SPEC.md) reste canonique ; [contrat adaptateurs](../EXCHANGE_ADAPTER_CONTRACT.md), [contrat stratégique](../STRATEGY_CONTRACT_V1.md) et [index](MODULE_INDEX.md) s'appliquent. Les valeurs non calibrées sont bloquantes pour l'activation correspondante ; les exemples ne sont pas des seuils de production.

## Purpose
Séparer taux observé, calendrier et paiement réalisé ; quantifier le carry attendu sur horizon explicite.
## Responsibilities
Normalisation signe et fréquence, observations as-of, version des échéances, projection conservative, settlement idempotent et reconciliation.
## Non-responsibilities
Ne traite pas l'indicatif comme un cashflow ; ne prédit pas la direction ; ne décide pas ouverture ; ne remplace pas ledger.
## Inputs
FundingRateObservation, FundingSchedule, FundingSettlement, positions et notional de règlement, mark price, FX, actual account history, source timestamps, H et haircut cfg.
## Outputs
FundingFeatures avec provenance, expected_funding_next_event_usd, expected_funding_horizon_usd, expected_holding_events, expected_net_edge contribution, realized payment signed, settlement quality et reason.
## Dependencies
InstrumentRegistry, ExchangeAdapter, FeeEngine, CollateralEngine, Ledger, Clock.
## State
Schedule effective-dated et map pending settlement par venue/account/instrument/settlement id ; chaque event observé ou réalisé distinct ; corrections append-only.
## Algorithms / formulas
Convention : f>0 longs paient shorts ; cashflow_quote = -signed_base_qty * settlement_price * f pour contrat linéaire seulement si formule venue confirmée, conversion selon devise de règlement et FX. Réel = paiement du relevé exchange rapproché ; estimation distincte. Annualisation simple f*365*86400/interval_seconds pour cadence régulière, taux constant hypothétique ; irrégulier -> série d'événements et horizon explicite, pas de 8h hardcodé. f=0,0001 donne 10,95% (8h), 21,90% (4h), 43,80% (2h), 87,60% (1h). Expected gross = somme sur règlements admissibles H du notional prévu * taux conservateur connu à t (min du next estimate/médiane/EWMA si valides, haircut validé pour taux positifs ; négatifs stressés sans les rendre artificiellement favorables). H et modèle à calibrer. Breakeven = premier k où carry cumulé attendu couvre coûts roundtrip + buffer défini ; si aucun k admissible, pas d'entrée. PnL réalisé signé et pénalités score séparés. En paper, prix/règle de settlement validés ; fallback midpoint de Nautilus classé scénario dégradé et non admissible comme preuve.
## Invariants
Un seul règlement logique par compte/instrument/échéance selon ID venue ; duplicate identique no-op, contradiction reconcile ; pas de taux final injecté avant available_ts ; ne pas extrapoler taux courant sans horizon ; aucun paiement en absence de preuve/donnée de simulation valide.
## Failure modes
Mark absent/stale, schedule change, missing rate, settlement tardif, source conflit, erreur FX : DATA_* / FUNDING_* ; empêcher entrée si requis et réconcilier les paiements ; pas de crédit fantôme.
## Risk interactions
OpportunityEngine utilise expected gross ; RiskEngine/Exit voient flip et gaps ; min-hold jamais prioritaire sur sécurité. Fees et coût capital distincts, pas de double comptage.
## Performance requirements
Event processing déterministe, cache schedule versionné ; profilage hors live, aucune cadence universelle.
## Metrics
funding_capture_ratio avec dénominateur explicite, expected_vs_realized_error, missed/duplicate/late settlements, schedule changes, forecast calibration.
## Persistence
Raw observations + schedules + settlement events, ledger signé avec provenance, correction links, config_id et label availability.
## Configuration
funding_haircut, horizon/expected_holding_events, staleness, min entry lead, no-trade window, forecast rule ; seuils non calibrés non activables.
## Tests
FU-01 signe long/short et taux négatif ; FU-02 1/2/4/8h ; FU-03 changement d'intervalle ; FU-04 indicatif sans cashflow ; FU-05 duplicate/conflit ; FU-06 mark/FX missing ; FU-07 known-at et paiement tardif ; FU-08 horizon multi-events/frais ; FU-09 parité paper vs relevé/fixture venue.
## Maturity / acceptance
P0 types et as-of ; P2 ledger exact ; P3 horizon validé et cfg-only ; P6 paiement/fees réconciliés par profil.
## Open calibrated parameters
H, convention de prix et devise de settlement, politique haircut et frais/FX, seuils et fallback scenarios ; pas de backtest réel avant validation dataset.
