# ExchangeAdapter

**Statut : contrat cible, non implémenté.** Phase 0/2/6 · Destination proposée : `funding_bot/data/adapters/ + execution/adapters/`.
Le [SPEC](../../SPEC.md) reste canonique ; [contrat adaptateurs](../EXCHANGE_ADAPTER_CONTRACT.md), [contrat stratégique](../STRATEGY_CONTRACT_V1.md) et [index](MODULE_INDEX.md) s'appliquent. Les valeurs non calibrées sont bloquantes pour l'activation correspondante ; les exemples ne sont pas des seuils de production.

## Purpose
Rendre la stratégie indépendante de l'exchange, sans rendre les règles économiques interchangeables.
## Responsibilities
Adapter public/private APIs ; normaliser et horodater données, ordres, fills, balances, positions et settlements ; exposer capabilities et erreurs ; reconnecter et réconcilier. NautilusTrader = candidat derrière interfaces, SDK officiel minimal = baseline/challenger par venue.
## Non-responsibilities
Ne décide ni score, taille, hedge, recovery, kill, ni comptabilité officielle ; pas de second ledger autoritaire ; pas de transfert cross-venue. Un connecteur disponible ne prouve ni disponibilité produit ni compatibilité.
## Inputs
VenueProfile vérifié, InstrumentKey, credentials scoped locaux, Clock, OrderRequest avec linked_intent_id et client_order_id déterministe, policy IOC, limites API ; raw venue messages.
## Outputs
DataSource (SPEC §7.2): ping, capabilities, get_instrument_metadata, get_funding_schedule(InstrumentKey), stream(clock). Broker (§7.3): ping, place_orders, cancel_order, query_order, sync_positions, get_balances, get_margin_state, get_fills, get_funding_settlements, get_fees, get_account_permissions ; DTO et extension de signatures à figer avant code. Chaque réponse porte scope compte/venue, event/received/available_ts, provenance, quality. OrderAck distingue ACCEPTED / REJECTED / UNKNOWN ; état d'exécution résolu par événements et reconciliation, pas par seul HTTP 200.
## Dependencies
CapabilityRegistry, InstrumentRegistry, FundingEngine, FeeEngine, MarginAndLiquidationEngine, Ledger SQLite, Clock et runner commun.
## State
Connection DISCONNECTED / SYNCING / READY / DEGRADED ; ordre intent persisted -> submit -> ack/unknown -> partial/terminal via ledger ; reconnect -> snapshot + replay delta/queries -> reconcile -> READY. Rate-limit et retries bornés cfg-only.
## Algorithms / formulas
1. Valider profil/capabilities et metadata effective-dated. 2. Journaliser intent avant émission. 3. Quantifier les quantités et prix dans le sens protecteur (buy arrondi vers le bas de la limite maximale, sell vers le haut du minimum ; quantité down sur step compatible). 4. Soumettre LIMIT IOC ; ACK n'est pas fill. 5. Consommer fills exacts et rapprocher frais, positions et settlement. 6. Timeout = UNKNOWN, interroger par identifiant avant retry ; ne jamais recréer intention. 7. Reconnect : suspendre nouvelles entrées jusqu'à résolution des ordres et marges. Comparer adapter minimal/Nautilus sur les mêmes fixtures ; inspecter fonctions source par venue et version, pas seulement la disponibilité d'un adapter.

Référence audit : Nautilus Binance config.rs 377–459, futures/data.rs 1854–1930, spot/execution.rs 1709–1752, futures/execution.rs 2852–2876 et 3677–4234 ; exemples historiques uniquement. Voir [audit](../RESEARCH_INTEGRATION_AUDIT.md). Pour OKX/Bybit/Hyperliquid/Kraken/Binance ou autre, dossier d'évidence dédié (API, mapping de champs, restrictions, comportements, tests et version) avant admission ; aucun adapter présélectionné.
## Invariants
Same-venue, no-lookahead, no live defaults ; aucune clé dans logs ; pas d'IOC émulé silencieusement ; reduce-only si vérifié et pertinent, pas de close qui inverse la position ; UNKNOWN jamais traité comme zéro ; pas de retry aveugle ; les réservations restent jusqu'à preuve terminale.
## Failure modes
Connexion perdue, rate-limit, snapshots incomplets, ordre ambigu, fill dupliqué, fee inconnue, API drift : reason stable, blocage entrée, retry sûr/reconcile, intervention opérateur si irrésolu. Pas d'augmentation pendant recovery.
## Risk interactions
RiskEngine décide permissions ; HedgeEngine gère l'exposition ; C0 hard-return reason unique préservé. Arrêt sécurité ne dépend pas du signal carry.
## Performance requirements
Pas de cible microseconde. Mesurer p50/p95/p99 submit->ack et fill->reconcile, débit replay, CPU/RSS sur même machine ; deadlines cfg, jamais accélération au prix des invariants.
## Metrics
adapter_errors, reconnect_count, unknown_order_age, duplicate_fills, clock_skew, reconciliation_diff, latency histogram, rate_limit_hits.
## Persistence
Raw/normalized events, capabilities version, mapping version, intents/acks/fills/settlements append-only logique, evidence et config_id ; secrets exclus.
## Configuration
venues[].adapter_id/version, endpoint profile vérifié, timeouts, max_retries, freshness, rate_limit, account mode ; défaut paper/no live ; aucune URL privée hardcodée dans core.
## Tests
EA-01 golden mapping deux profils synthétiques différents ; EA-02 IOC buy/sell cap + step/minimum ; EA-03 partial/reject/unknown + retry + restart ; EA-04 reconnect et message hors ordre ; EA-05 duplicate fill/fee ; EA-06 permissions expirées ; EA-07 same core paper/live intents ; EA-08 comparaison SDK/Nautilus sans clés live ; EA-09 venue ne supportant pas reduce-only/IOC => blocage live.
## Maturity / acceptance
P0 interfaces/fixtures ; P2 broker et parité ; P6 pack d'admission par venue, licence/SBOM, paper >=48h, validation explicite. Tous les invariants critiques réussis, aucune divergence inexpliquée.
## Open calibrated parameters
Premier profil réel, version release, SLA et budget de ressources, méthode de réconciliation pour chaque venue ; à vérifier via source officielle et sandbox autorisé.
