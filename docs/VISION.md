# 0) Vision globale

> Vision actualisée 2026-12-10 : stratégie long spot/short perp same-venue, réutilisable sur plusieurs exchanges admissibles. Core déterministe propriétaire ; scanner global en V2 ; cross-exchange distinct V3. Les bibliothèques externes retenues sont des candidats limités à leurs responsabilités (voir [audit](RESEARCH_INTEGRATION_AUDIT.md)).

Deux “produits” dans un seul codebase :

1. **Core engine (commun)**


- Features déterministes

- Market safety (scores + framework 3 questions)

- Arbre logique déterministe (decision engine)

- Risk engine (caps, cooldown, kill switch)

- State machine

- Observabilité (logs, metrics, replay)


2. **Deux runners (même pipeline)**


- **Backtest runner** : exécution “dans le temps” sur datasets versionnés par venue (event-driven / cycle-driven)

- **Live runner** : exécution en temps réel via API de la venue configurée et autorisée


Règle : **mêmes décisions / même pipeline**. Seule la couche “broker/data source” change.

---

# 0.5) Strategy Contract v1 (validé)

La stratégie v1 est désormais figée par le SPEC :

```text
Long spot + short perpetual linéaire sur la même venue éligible
```

Objectif :

- acheter le spot ;
- shorter le perp du même symbole ;
- viser une neutralité delta en unités normalisées (`hedge_ratio_target = 1.0`, convention proposée à valider), et surveiller séparément le basis et le notionnel ;
- capter uniquement un funding positif **net** ;
- ne jamais ouvrir une jambe seule volontairement ;
- traiter `spot_only`, `perp_only`, `notional_mismatch`, `unknown_fill_state` comme états dégradés.

Le bot n'ouvre pas parce que le funding brut est positif. Il ouvre seulement si :

```text
expected_net_edge =
    funding attendu conservateur
  - fees roundtrip
  - slippage roundtrip
  - pénalités basis/liquidité/volatilité/funding flip
  - safety buffer
```

Règles v1 :

- `MARKET_OK` uniquement pour les nouvelles entrées ;
- `MARKET_DEFENSIVE` bloque les nouveaux `OPEN` ;
- `MARKET_NO_TRADE` bloque entrée, augmentation et rotation ;
- funding négatif exploité = interdit en v1 ;
- cross-exchange, DEX/CEX, perp/perp, short spot = hors scope v1 ;
- buy spot avant short perp à l'ouverture ;
- close perp avant sell spot à la fermeture ;
- exits de sécurité prioritaires : kill switch, margin/liquidation, leg mismatch, data hard fail.

Les seuils exacts restent à calibrer : edge minimum, liquidation distance, hedge drift, spread, slippage, gates pass/fail.

---

# 1) Doctrine (non négociable)

## 1.1 Ce que le bot est

- Bot **déterministe**, basé sur règles (cause → effet).

- Capture d’edge par :

    - **carry/funding** (si stratégie d’arbitrage)

    - et surtout **filtrage de zones dangereuses** (éviter purge/manip).


## 1.2 Ce que le bot n’essaie pas de faire

- ❌ prédire BTC/ETH

- ❌ timer tops/bottoms

- ❌ anticiper news/hacks

- ❌ “deviner” une manipulation avant signal

- ❌ direction pure


## 1.3 Ce que le bot optimise réellement

- **Survie + robustesse**

- “Éviter > gagner”

- Explicable, loggable, auditable, vendable


---

# 2) Normalisation & stats (système adaptatif)

Objectif : **zéro seuil absolu fragile**.

- **Rolling windows** (paramétrables) : interdit de “voir le futur”.

- **Z-score** : z=(x−μt)/σtz=(x-\mu_t)/\sigma_tz=(x−μt​)/σt​

- **Percentiles** : position relative vs fenêtre historique

- **Rolling corr** : corr(x,y) sur fenêtre glissante

- Optionnel : EWMA (moyennes/variances exponentielles)


Principe : on trade/filtre une **anomalie relative**, pas un niveau.

---

# 3) Variables d’état (priorité 1)

Ce sont celles qui “préparent” les mouvements.

## 3.1 Dérivés / positionnement

- Funding rate (niveau + durée + dérivée)

- Open Interest (niveau + variation)

- Long/Short ratio (si dispo)

- Leverage estimé / concentration (proxy)


## 3.2 Marché (structure, non directionnel)

- Volatilité réalisée / variance

- Compression de range

- Wicks / spikes + retracement (proxy stop hunting)

- Distance au VWAP


## 3.3 Microstructure / contraintes

- Volume spot / liquidité

- Spread / bid-ask (ou proxy)

- Slippage estimé

- Fees


## 3.4 Système

- PnL, equity

- Drawdown (jour/global)

- Turnover

- Exposition/leverage courant

- Cooldown


---

# 4) Features déterministes à calculer (facts)

## 4.1 Funding

- `funding_raw`

- `funding_z_ewna (window)`

- `funding_percentile(window)`

- `funding_delta` (Δ funding)

- `funding_time_at_extreme` (durée au-dessus d’un seuil percentile/z)


## 4.2 OI / positioning

- `oi_raw`

- `oi_delta`

- `oi_z/percentile` (optionnel)

- `long_short_ratio` (si dispo)


## 4.3 Prix structurel

- `realized_vol(window)` / variance

- `range_compression` (ratio vol court/vol long, ou ATR% court/long)

- `wickiness` (proxy)

- `dist_vwap`


## 4.4 Microstructure

- `volume_spot` + percentile

- `spread` (bid/ask) + percentile

- `slippage_proxy`


## 4.5 Système

- `equity`, `pnl_net`

- `dd_daily`, `dd_global`

- `turnover`

- `exposure`, `leverage`

- `cooldown_active`


---

# 5) Scores (résumés explicables)

## 5.1 Score compression

- détecte marché “trop propre / trop étroit”

- input : vol/ATR/range + évolution


## 5.2 Score décorrélation

- rupture des relations “saines” :

    - funding ↔ price structure

    - funding ↔ OI

    - funding ↔ volume spot

- but : funding extrême sans confirmation


## 5.3 Score dominance long/short

- asymétrie de douleur (qui paiera la purge)

- si long/short pas dispo : proxy via (funding, OI, structure)


## 5.4 Score microstructure

- liquidité OK vs dégradation (spread, volume, slippage)


---

# 6) Framework “3 questions” (gating)

Avant toute action :

1. **Système chargé ?**
    funding extrême + OI élevé + levier concentré

2. **Seuil proche ?**
    liquidations / range comprimé / niveau structurel

3. **Frein actif ?**
    arbitrage/dissipation, vol déjà haute, rotation spot


Sortie = `MARKET_OK` / `MARKET_DEFENSIVE` / `MARKET_NO_TRADE`

---

# 7) Arbre logique déterministe (decision engine)

Priorité stricte : sécurité → validité → marché → opportunité → exécution.

1. **Kill switches**


- licence/erreur critique → `RISK_OFF`

- drawdown > DD_max → `STOP` (best effort close) puis stop

- data invalid / trous / retard funding → `RISK_OFF` ou mode dégradé


2. **FILTRES microstructure**


- spread > max → `NO_TRADE`

- volume < min → `NO_TRADE`

- latence/rate limit KO → `NO_TRADE` / degrade


3. **Market safety**


- règle d’or :

    - funding élevé + compression + décorrélation ⇒ `NO_TRADE` (ou DEFENSIVE sévère)

- charge + seuil + pas de frein ⇒ `MODE_RISQUE` (réduction/hedge/skip)


4. **Opportunity (stratégie)**


- Strategy Contract v1 :

    - Long spot + short perpetual linéaire sur la même venue éligible ;

    - funding positif net uniquement ;

    - edge net conservateur après fees/slippage/basis/liquidité/volatilité ;

    - aucune nouvelle entrée si `MARKET_DEFENSIVE` ou `MARKET_NO_TRADE`.


5. **Sortie**


- exits de sécurité : kill switch, margin/liquidation, leg mismatch, data hard fail

- exits économiques : funding négatif hard/persistant, edge net négatif, basis hard, timeout

- stop/timeouts

- cooldown post-event


6. **Exposition adaptative**


- 0 / 25 / 50 / 100% selon état

- caps : max exposure, max leverage, max positions


Chaque décision renvoie :

- action (OPEN/CLOSE/HOLD/SKIP/RISK_OFF/STOP)

- reason codes (liste)

- snapshot features/scores


---

# 8) Calibration (grid search)

On optimise des **garde-fous** :

- fenêtres rolling (z/percentile/corr/vol)

- seuils P/Z

- filtres (vol, spread, volume)

- cooldowns

- stops “soft”

- caps “soft”


Hard limits (survie) : fixés ou très bornés.

Sortie attendue :

- **top-k**

- **ranges stables** (zone de paramètres), + fallback safe


---

# 9) Validation propre (série temporelle)

Obligatoire :

- **par année (2019→2025)**

- **par actif**

- **par régime** (vol faible vs vol élevée)

- **sous-périodes aléatoires**


Méthode :

- walk-forward (train → validate futur → glisser)

- purge/embargo si chevauchements (si nécessaire)


---

# 10) Monte Carlo / Stress tests

Sur top-k :

- bootstrapping trades

- bruit fees/slippage

- randomisation fills/latence

- trous de données simulés

- stress périodes extrêmes


Mesures :

- distribution PnL

- distribution MaxDD

- worst-case percentiles

- probabilité de ruine / dépassement DD critique


### Backtest

- ingestion datasets versionnés par venue (funding, OI, prix, volume)

- exécution **pas à pas dans le temps**

- aucun accès au futur

- funding appliqué aux règlements du calendrier effectif par venue/instrument, sans cadence imposée


### Parité stricte

Même pipeline que le live :

- data → features → decision → risk → broker → ledger


Seuls Clock, DataSource et Broker changent selon mode ; core commun et contrats identiques.


## 10,5) Paper Test 48h — PROTOCOLE FINAL (OBLIGATOIRE)

### Objectif A — Stabilité logicielle

- 0 crash

- reconnexion propre

- gestion erreurs réseau

- respect rate limits

- state cohérent après reboot

- idempotence (pas de double entry)


### Objectif B — Validité logique (sanity)

- décisions cohérentes

- filtres NO_TRADE déclenchés correctement

- PnL paper plausible

- funding appliqué correctement


### À décider / implémenter

**Simulation exécution**

- prix : close candle / mid price / mark price (choix unique)

- slippage : fixe ou proportionnel

- fees : maker / taker


**Funding paper**

- appliqué au funding event réel (schedule versionné par instrument ; pas de 8 h imposé)

- funding = notionnel de règlement × taux réalisé signé selon règle venue, devise et FX explicites ; aucun paiement depuis une observation indicative

- anti-doublon strict


### Critères “OK pour live”

- 0 crash / 48h

- 0 incohérence state

- 0 erreur critique licence/exchange

- métriques générées :

    - PnL

    - max DD paper

    - nb trades

---

# 11) Fonction objectif (sélection robuste)

Pas “max PnL”.

- Sharpe / Sortino (qualité) **non central**

- Max drawdown, Calmar (survie)

- Profit factor

- Turnover (réalisme)

- Stabilité inter-années

- Cross-assets

- Worst-case MC


Score composite type :

- `median_sharpe - α*maxDD - β*var_yearly - γ*turnover`


- contraintes de survie (années positives, DD max, perf en vol haute)


---

# 12) Exclusions décisionnelles (scope volontaire)

Exclus du moteur :

- régression logistique

- decision trees ML / arbres de régression

- ridge/lasso/elastic net décisionnaires

- RL


Autorisé uniquement en **analyse** (diagnostic), jamais “dernier mot”.

---

# 13) Observabilité (vendable = auditable)

## 13.1 Logs structurés (obligatoire)

Chaque cycle :

- timestamp

- features clés (funding raw/z/pctl, OI/ΔOI, vol, spread, volume, VWAP dist)

- scores (compression/décorrélation/dominance)

- état machine (INIT/PAPER/LIVE/RISK_OFF/STOP)

- décision + reason codes

- exécution (order ids, retries, partial fills)

- pnl/equity/dd


## 13.2 Replay (obligatoire)

- rejouer une journée/période :

    - décisions + valeurs features/scores

    - utile debug et preuve


## 13.3 Metrics runtime

- pnl net, dd, turnover

- ratio NO_TRADE / TRADE

- erreurs data/execution

- latence, slippage observé


---

# 14) Architecture logicielle (dossiers, rôles)

La structure cible (feuille blanche) :

`funding_bot/   README.md   pyproject.toml / requirements.txt    config/     schema.py            # validation stricte types/ranges     defaults.yaml     loader.py    domain/     models.py            # dataclasses: MarketTick, Features, Scores, Decision, Order, Position, PortfolioState     enums.py             # states, actions, reason codes    data/     adapters/       <venue>_live.py    # API live derrière interface       venue_dataset.py # lecture datasets (parquet/csv)     cache.py             # buffers rolling par symbole     integrity.py         # trous, retards, alignement funding timestamps     normalization.py     # z, percentile, corr    features/     compute.py           # calc features déterministes (facts)     vwap.py     volatility.py     microstructure.py    scores/     compression.py     decorrelation.py     dominance.py     aggregate.py    strategy/     market_filter.py     # framework 3 questions + rule d’or     decision_engine.py   # arbre déterministe, priorité gates     sizing.py            # exposition adaptative     exits.py             # sorties, timeouts, cooldown logic    risk/     risk_engine.py       # caps, dd, leverage, cooldown     kill_switch.py       # best effort close + stop     limits.py    execution/     broker_interface.py  # place/cancel/query     <venue>_broker.py     paper_broker.py     ledger.py            # idempotence, recovery, order tracking     slippage_model.py     fees.py    state/     state_machine.py     # INIT → PAPER/LIVE → RISK_OFF → STOP    backtest/     runner.py            # run time-driven     walkforward.py     grid_search.py     stress_test.py     reporting.py    observability/     logger.py            # JSON logs     metrics.py     replay.py     telemetry.py         # optional (telegram)    tests/     unit/     integration/`

---

# 15) Backtest “time-driven” sur datasets versionnés par venue (obligatoire)

## Exigence

Le backtest doit :

- lire des datasets (funding, ohlc, OI, volume, bid/ask si dispo),

- **avancer dans le temps** (event-driven ou cycle-driven),

- appeler **exactement le même pipeline** que le live :

    - data → features → scores → decision → broker(paper) → portfolio → logs.


## Mécanique

- Un “clock” ou “event stream” fournit des ticks (ex: toutes les minutes ou à chaque funding event).

- Les features rolling utilisent uniquement l’historique disponible à `t` (pas de fuite).

- Les ordres sont exécutés par `paper_broker` avec fees/slippage configurables.


---

# 16) Déploiement (obligatoire)

## Live runner

- process unique, relançable

- state persisted (ledger + positions + last timestamps)


## Conventions prod

- `.env` + config yaml, validés strictement

- logs JSON + rotation

- modes :

    - `--paper`

    - `--live`

    - `--backtest`

    - `--dry-run` (decision only)


## Sécurité

- idempotence via `ledger`

- kill switch central

- recovery sur restart :

    - lire ledger

    - resynchroniser positions

    - reprendre au dernier timestamp safe


---

# 17) Roadmap (implémentation par couches, sans cafouillage)

**Phase 0 — Skeleton (vertical slice minimal)**

- config validée

- domain models

- state machine minimale

- data adapter dataset (mock 1 symbole)

- features minimales (funding raw, vol)

- decision engine minimal (kill switch + filtres basiques)

- paper broker minimal + ledger minimal

- logs structurés


**Phase 1 — Safety layer**

- rolling z/percentile/corr

- scores compression/décorrélation

- framework 3 questions + règle d’or


**Phase 2 — Execution robuste**

- idempotence complète

- partial fills

- recovery restart

- kill switch “best effort close”


**Phase 3 — Strategy v1 paper**

- long spot + short perp en paper

- edge net complet

- exits funding/basis/margin/hedge drift

- partial fills / leg mismatch auditables

**Phase 4 — Backtest sérieux**

- runner time-driven multi-assets 2019–2025

- reporting année/actif/régime

- walk-forward


**Phase 5 — Calibration & stress**

- grid search des garde-fous

- Monte Carlo / stress tests top-k


**Phase 6 — Live**

- adaptateur live par venue

- paper parity

- monitoring + replay
- packaging vendable : Docker, `.tar.zst`, install 1 commande
- protection IP réaliste : source sensible absent, coeur compilé, watermark
- licence online : anti-partage, révocation, grace period
- paiement + delivery : BTCPay, orders, licences, lien/email
- production readiness : CI, security scans, migrations, backups, rollback


## Contrats multi-venue

Le [MODULE_INDEX](specs/MODULE_INDEX.md) formalise les nouvelles briques dans le core existant, sans ajouter quinze services. Le projet reste un moteur cash & carry déterministe same-venue avec recherche offline. La compatibilité et le risque sont vérifiés par profil ; pas de dépendance Binance ni d'activation live par défaut. Les paramètres et packages ne sont pas considérés validés sans les preuves prévues.
