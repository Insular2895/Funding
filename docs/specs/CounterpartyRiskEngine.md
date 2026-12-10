# CounterpartyRiskEngine

**Statut : contrat cible, non implémenté.** Phase 1/3/6 · Destination proposée : `funding_bot/risk/counterparty.py`.
Le [SPEC](../../SPEC.md) reste canonique ; [contrat adaptateurs](../EXCHANGE_ADAPTER_CONTRACT.md), [contrat stratégique](../STRATEGY_CONTRACT_V1.md) et [index](MODULE_INDEX.md) s'appliquent. Les valeurs non calibrées sont bloquantes pour l'activation correspondante ; les exemples ne sont pas des seuils de production.

## Purpose
Limiter le capital à risque auprès d'une venue/entité/groupe indépendamment du carry.
## Responsibilities
Mesurer exposition économique et dépôt à risque par venue/entité/groupe, concentration, statut opérationnel et plafonds ; réserver les engagements avant ordre.
## Non-responsibilities
Ne note pas solvabilité à partir d'une rumeur, ne garantit pas remboursements, n'effectue pas transfert automatique, ne mutualise pas marges.
## Inputs
Balances et positions par compte, ownership/entité/groupe vérifiés, FX, claims, pending deposits/withdrawals, reserved capital, portfolio equity, caps cfg, lifecycle/eligibility.
## Outputs
CounterpartyAssessment {venue/entity/group,capital_at_risk_usd,projected_exposure_usd,concentration,available_headroom,quality,reason_codes}.
## Dependencies
CollateralEngine, CapabilityRegistry, InstrumentRegistry, LifecycleEngine, Allocator/RiskEngine, Ledger.
## State
Snapshots d'exposition et réservations par scope ; liens entity/group versionnés ; transactions pending identifiées une seule fois.
## Algorithms / formulas
Capital_at_risk = valeur positive des claims/actifs confiés à l'entité (cash, spot, collateral, positive derivative claims si non déjà inclus dans equity wallet) + fonds en transit exposés non déjà comptés ; ne pas réduire par un hedge sur une autre venue ou déduire une dette sans droit de netting documenté. Utiliser décomposition wallet/positions sans double compte ; si composition inconnue, bloquer nouvelles entrées. Projected = current + incremental capital at risk (réservations non déjà incluses), éviter recompter un achat spot financé par cash déjà déposé. concentration = capital_at_risk / positive portfolio equity définie et FX as-of ; cap min(absolu, relatif, entity/group). Ex. equity 20k, dépôt A 6k, cap A hypothétique 25% -> limite 5k, aucune nouvelle augmentation ; ne pas traiter le dépassement comme ordre automatique. Exposition de marché notionnelle séparée des actifs confiés.
## Invariants
Aucun cap implicite, pas de netting cross-venue, pas de doublon pending transfers, group unknown => no entry si cap group requis. Cap safety indépendant de score/rendement.
## Failure modes
Withdrawals suspendus, status inconnu, ownership ambigu, exposure cap breached : restriction entrée/augmentation, review ou réduction conforme cfg ; pas de promesse de retrait.
## Risk interactions
RiskEngine et allocator appliquent minimum des caps compte/venue/entity/group/global, indépendamment de C0. Dépassement passif documenté, plan de réduction sécurisé ; pas de liquidation forcée sans policy.
## Performance requirements
Snapshot par cycle et avant reservation ; atomic check/reserve dans ledger, refresh cfg.
## Metrics
capital_at_risk, concentration_by_venue/entity/group, cap_headroom, unresolved_transit, exposure_quality.
## Persistence
Counterparty profile/evidence version, snapshot/limits, reservation lifecycle, event and reason code, portfolio equity version.
## Configuration
risk.max_venue_capital_at_risk_usd/pct, max_entity/group equivalents, exposure_definition_version, buffers, suspension policy ; seuils null non live.
## Tests
CP-01 exemple cap 25% ; CP-02 achat cash->spot sans double compte ; CP-03 multi-wallet/claims ; CP-04 transit compté une fois ; CP-05 groupe commun ; CP-06 FX unknown ; CP-07 concurrent reservations ; CP-08 retrait suspendu.
## Maturity / acceptance
P1 contrat et garde statut ; P3 caps allocator et tests ; P6 preuves entité/ownership et règles effectives.
## Open calibrated parameters
Limites absolues/relatives, groupe économique, traitement juridique des claims et méthode equity ; à valider sans inventer score solvabilité.
