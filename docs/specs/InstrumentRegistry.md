# InstrumentRegistry

**Statut : contrat cible, non implémenté.** Phase 0 · Destination proposée : `funding_bot/data/instrument_registry.py`.
Le [SPEC](../../SPEC.md) reste canonique ; [contrat adaptateurs](../EXCHANGE_ADAPTER_CONTRACT.md), [contrat stratégique](../STRATEGY_CONTRACT_V1.md) et [index](MODULE_INDEX.md) s'appliquent. Les valeurs non calibrées sont bloquantes pour l'activation correspondante ; les exemples ne sont pas des seuils de production.

## Purpose
Identifier sans ambiguïté les paires et convertir leurs unités avant toute décision ou ordre.
## Responsibilities
Référentiel versionné instruments, mapping actif canonique, multiplicateur, précision, statut, quote/settle, contraintes et historique.
## Non-responsibilities
Ne score pas le marché et ne déduit pas identité du ticker seul ; pas de support inverse/quanto en V1.
## Inputs
Metadata spot/perp officielle, CanonicalAssetId avec evidence, contract multiplier et convention de quantité, base/quote/settle, tick, step, min_notional, status, effective_from, available_ts.
## Outputs
InstrumentKey(venue_id,product_type,venue_symbol,contract_version), PairKey(venue,spot_key,perp_key,account_context), normalized base units, quantization rules, quality/reason.
## Dependencies
ExchangeAdapter, CapabilityRegistry, LifecycleEngine, Recorder.
## State
Snapshots effective-dated immutables ; alias/renames non destructifs ; paire vérifiée et invalidée sur nouveau contrat.
## Algorithms / formulas
q_base = q_contracts * multiplier_base_per_contract pour linéaires si convention documentée ; notional_quote = abs(q_base)*price_quote_per_base. Si quote venue par lot, normaliser prix d'abord. Convertir en USD au FX as-of ; utiliser Decimal pour tick/step. Quantité <= cible, arrondi down compatible avec lot ; vérifier min/max notional après arrondi, cap prix côté buy/sell. PairKey exige même CanonicalAssetId, même venue et comptes compatibles. Exemple synthétique : 5 contrats de 1000 unités, prix par contrat 2 USD -> 5000 unités, prix/base 0,002 USD, notional 10 USD ; 1000PEPE n'est pas une règle universelle de parsing.
## Invariants
Jamais match par ticker seul, jamais multiplier implicite, jamais float arrondi non contrôlé pour ordre ; état ancien ne vaut pas nouveau ; clé account/venue obligatoire.
## Failure modes
Collision ticker, metadata contradictoire, tick/step inconnu, taille sous minimum, symbole delisté : reject, pas de conversion approximative.
## Risk interactions
Bloque entrée sur mapping/precision inconnus ; pour position existante préserver historique et requérir reconciliation, pas de remapping automatique.
## Performance requirements
Cache par InstrumentKey/version, lookup déterministe ; refresh metadata hors décision.
## Metrics
mapping_reject_count, metadata_age, precision_rejects, version_changes.
## Persistence
Raw exchangeInfo/metadata hash, mapping registry, metadata_version, events ; dataset inclut instruments sortis de l'univers.
## Configuration
instrument_registry.source, mapping approvals, freshness, precision policy ; pas de listes implicites.
## Tests
IR-01 ticker collision ; IR-02 multiplicateur et prix/lot ; IR-03 buy/sell cap arrondi ; IR-04 min notional après quantization ; IR-05 inverse/quanto rejet ; IR-06 renommage as-of ; IR-07 paire cross-venue rejet.
## Maturity / acceptance
P0 deux profils synthétiques et tests unitaires ; avant admission live fixtures réelles de la venue.
## Open calibrated parameters
Mappings et conventions par venue à valider sur API officielles ; support seulement linéaire en V1.
