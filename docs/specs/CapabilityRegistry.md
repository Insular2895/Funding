# CapabilityRegistry

**Statut : contrat cible, non implémenté.** Phase 0/1/6 · Destination proposée : `funding_bot/data/capability_registry.py + config/venues/`.
Le [SPEC](../../SPEC.md) reste canonique ; [contrat adaptateurs](../EXCHANGE_ADAPTER_CONTRACT.md), [contrat stratégique](../STRATEGY_CONTRACT_V1.md) et [index](MODULE_INDEX.md) s'appliquent. Les valeurs non calibrées sont bloquantes pour l'activation correspondante ; les exemples ne sont pas des seuils de production.

## Purpose
Décider si une combinaison venue/entité/produit/compte est techniquement et juridiquement admissible.
## Responsibilities
Maintenir profil et preuves effective-dated ; distinguer capacité technique, droit du compte, droit produit, état opérationnel et fraîcheur ; fournir gating, sans exécuter.
## Non-responsibilities
Ne donne pas d'avis juridique, n'infère pas licence dérivés à partir de MiCA, ne contourne pas restrictions ; ne prend pas de décision stratégique.
## Inputs
VenueProfile, résidence/catégorie client déclarées et vérifiées, entité, droits API, compte spot/dérivés, docs officielles, proof ids, product/margin mode, adapter/version, timestamps.
## Outputs
EligibilityDecision {profile_id,status,required_capabilities,missing,stale,reason_codes,evidence_ids,as_of,expires_at}; status UNKNOWN / RESEARCH_ONLY / PAPER_ALLOWED / LIVE_APPROVED / SUSPENDED / RETIRED. Capability evidence states ABSENT / UNKNOWN / VERIFIED / STALE.
## Dependencies
ExchangeAdapter, InstrumentRegistry, LifecycleEngine, RiskEngine, deployment contract.
## State
Version immutable de profil + événements de suspension/expiry ; re-evaluate à démarrage, changement et cadence cfg. LIVE_APPROVED requiert approbation explicite et preuves non expirées ; état absent => UNKNOWN.
## Algorithms / formulas
Gate live = autorisation entité ET produit ET compte ET capacité spot/linear perp/IOC protégé/lookup fills et positions/fees/marge/settlements/metadata/lifecycle ET validation opérationnelle ET revue licence. Les preuves sont indépendantes ; toute condition obligatoire inconnue bloque entrée. Lecture/recherche seulement si autorisée. Une perte de droit suspend nouvelles entrées ; exposition existante -> procédure opérateur légale et réconciliation, jamais contournement.
## Invariants
Aucun exchange live par défaut ; aucune présomption France/UE ; pas de VPN/fausse catégorie ; ne pas assimiler licence plateforme et autorisation du produit ; snapshot historique ne vaut pas autorisation actuelle.
## Failure modes
Expiry, juridiction/entité change, API permission denied, source contradictoire : CAPABILITY_UNKNOWN ou VENUE_INELIGIBLE, suspendre entrée ; intervention si droit de fermer incertain.
## Risk interactions
Permet uniquement une restriction supplémentaire ; l'autorisation ne court-circuite ni C0 ni RiskEngine. Ne bloque pas automatiquement une sortie de sécurité légalement permise.
## Performance requirements
Lookup versionné borné, refresh hors hot path ; evidence et TTL configurés.
## Metrics
eligibility_rejects, capability_stale_count, age_of_evidence, profile_transitions.
## Persistence
Registry versionné, source/url/date/hash/reviewer, event ledger; pas de PII ou clés dans artefacts publics.
## Configuration
venues[].eligibility, required_capabilities, refresh/expiry, approval record ; aucun fallback.
## Tests
CR-01 UNKNOWN défaut ; CR-02 MiCA spot sans droit dérivé => deny ; CR-03 droits expirés au milieu du run ; CR-04 changement d'entité ; CR-05 absence IOC/marge ; CR-06 replay as-of ; CR-07 paper allowed != live approved.
## Maturity / acceptance
P0 types/fixtures, P1 garde active, P6 preuves réelles, approbation et tests par profil.
## Open calibrated parameters
Éligibilité effective de chaque venue/entité/produit et TTL ; revue avant déploiement, sans affirmation de disponibilité actuelle.
