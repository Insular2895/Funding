# ROADMAP.md — ordre d’exécution non discutable

> Révision 2026-12-10 : roadmap V1 exchange-agnostic, same-venue, aucun exchange par défaut. Les contrats [adaptateurs](docs/EXCHANGE_ADAPTER_CONTRACT.md) et [audit R&D](docs/RESEARCH_INTEGRATION_AUDIT.md) s'appliquent à chaque ticket. Les candidats externes ne sont pas des dépendances approuvées. Respecter l'ordre ci-dessous, sans créer de moteur HFT.

  
  

## 0) Règles de conduite (bloquantes)

  

- **Un pipeline unique**, enrichi couche par couche (backtest / paper / live = mêmes modules, seules les implémentations changent).

- **Chaque phase doit tourner end-to-end** avant de passer à la suivante.

- **Aucune feature “future”** n’est utilisée sans tests.

- **Toute modification de comportement / contrat / convention doit d’abord être écrite dans `SPEC.md`, puis implémentée.**

- Avant toute campagne Phase 4/5 : **valider le scope dataset** (années, symboles, granularité, source).

  
  

# **Phase -1 — Structure du repo, workflow Git et discipline de merge (bloquant)**

  

## Objectif

  

Mettre en place **une base de travail propre, contrôlée et réversible**, permettant :

  

- d’avancer vite sans casser le bot,

- de tester sans polluer `main`,

- de collaborer (humain + IA) sans ambiguïté,

- de garantir que `main` reste **toujours stable et vendable**.

  

👉 **Aucune phase fonctionnelle (Phase 0, 1, …) ne peut démarrer tant que cette phase n’est pas terminée.**

  

---

  

## Livrables obligatoires

  

### L-1.1 — Branche `main` verrouillée (source stable)

  

- `main` représente **la version stable, exécutable et non cassée** du bot.

- Interdiction de pousser directement sur `main`.

- Toute modification passe par une branche dédiée + merge contrôlé.

  

---

  

### L-1.2 — Convention de branches (obligatoire)

  

Création et adoption des branches suivantes :

  

- `main`

→ version stable, vendable, démontrable

- `develop` (optionnel mais recommandé)

→ intégration intermédiaire de features validées

- `feature/<nom_feature>`

→ nouvelle fonctionnalité complète

- `fix/<nom_fix>`

→ correction ciblée (bug, edge case)

- `experiment/<nom>`

→ tests exploratoires, jamais mergés directement

  

⚠️ **Aucun commit métier sur `main`.**

  

---

  

### L-1.3 — Règle de merge (référence SPEC 19.8)

  

Avant merge vers `main`, toute feature doit obligatoirement avoir :

  

1. été testée en isolement,

2. été testée en tant que feature complète,

3. été testée end-to-end avec le bot complet.

  

Si une feature échoue à l’un de ces niveaux :

  

- elle reste sur sa branche,

- ou elle est abandonnée sans impacter `main`.

  

---

  

### L-1.4 — Structure du repository figée

  

La structure du repo doit être créée **avant toute logique métier** :

  

`project-root/ ├─ SPEC.md ├─ ROADMAP.md ├─ README.md ├─ .gitignore ├─ .env.example ├─ docs/ │ ├─ STRATEGY_CONTRACT_V1.md │ ├─ DEPLOYMENT_CONTRACT.md │ ├─ IP_PROTECTION_CONTRACT.md │ ├─ VISION.md │ └─ FEATURES.md ├─ pyproject.toml ├─ funding_bot_cli.py ├─ funding_bot/ │ ├─ config/ │ ├─ domain/ │ ├─ data/ │ ├─ features/ │ ├─ scores/ │ ├─ strategy/ │ ├─ risk/ │ ├─ execution/ │ ├─ runners/ │ ├─ observability/ │ └─ state/ ├─ tests/ │ ├─ unit/ │ ├─ integration/ │ └─ e2e/ ├─ runs/ │ ├─ backtests/ │ ├─ reports/ │ ├─ logs/ │ └─ control/ ├─ docker/ └─ infra/`

  

👉 Cette arborescence est **figée**.

Toute extension se fait par ajout de sous-modules, jamais par bricolage.

  

---

  

### L-1.5 — Discipline de commits

  

Chaque commit doit :

  

- avoir un message explicite,

- correspondre à **une seule intention**,

- être réversible sans casser le pipeline.

  

Interdit :

  

- commits “fourre-tout”,

- code mort,

- TODO non tracés.

  

---

  

## Definition of Done — Phase -1

  

La Phase -1 est considérée terminée **uniquement si** :

  

- la branche `main` est stable et vide de logique expérimentale,

- les conventions de branches sont connues et appliquées,

- la structure du repo est en place,

- la règle de merge (SPEC 19.8) est acceptée comme **loi du projet**,

- le projet peut être repris par un autre humain ou une autre IA **sans ambiguïté**.

  

---

  

## Règle absolue

  

> Tant que la structure n’est pas propre,

> **aucune intelligence ne peut émerger du bot.**

  

---

  

## 1) Phase 0 — Skeleton + vertical slice

  

Livrable :

  

- backtest time-driven

- 1 symbole

- 1 semaine

- logs JSONL (1 ligne/cycle)

- HOLD only

- 0 crash

  

### Tickets

  

#### P0.1 Config (strict)

  

- `config/schema.py` : typage strict + ranges + defaults explicites

- `config/defaults.yaml` : valeurs minimales (no fallback implicite)

- `config/loader.py` : merge preset + yaml + env, puis `validate_config()` (échec si manquant)

  

#### P0.2 Domain (minimal mais “SPEC-compatible”)

  

- `domain/enums.py` :

- RunnerMode, ExecutionMode, RunMode, BotState, MarketMode, Action, ReasonCode (subset Phase 0)

- `domain/models.py` minimal :

- `MarketTick(ts, symbol, venue, mark_price, funding_rate?, meta)`

- `MarketAssessment(market_mode, reasons, notes)`

- `Decision(ts, action, symbol, market_mode, target_exposure, reasons, snapshots minimal)`

- (PortfolioState minimal si nécessaire pour runner)

  

> Note : `Decision.target_exposure` **obligatoire dès Phase 0** (même si 0.0).

  

#### P0.3 Data (dataset minimal)

  

- `backtest/dataset_adapter.py` :

- lit CSV/Parquet minimal

- stream trié par `ts`

- remplit `MarketTick.meta.run_id`

- funding mock autorisé **mais** déjà conforme à la règle “funding = events”

  

#### P0.4 Cache (append-only)

  

- `data/cache.py` :

- buffers rolling par symbole

- aucune logique métier

  

#### P0.5 Features minimal

  

- `features/compute.py` :

- `funding_raw` (mock ok)

- `realized_vol_short` simple (optionnel)

  

#### P0.6 Scores minimal

  

- `scores/compute.py` :

- `compression_score` stub (0..1) ou constant cfg-only (temporaire, mais explicitement)

- `decorrelation_score` stub idem

  

#### P0.7 Strategy minimal

  

- `strategy/market_filter.py` :

- renvoie `MARKET_OK` par défaut (mais cfg-only)

- `strategy/decision_engine.py` :

- Phase 0 = `Action.HOLD`, `target_exposure=current_exposure` (0.0)

- reasons codifiées

  

#### P0.8 Runner end-to-end

  

- `runners/base_runner.py` (pipeline complet, même si modules encore simples) :

1. integrity.validate

2. cache.update

3. features.compute

4. scores.compute

5. market_filter.evaluate

6. decision_engine.decide

7. logger.log_cycle

  

#### P0.9 Observability

  

- `observability/jsonl_logger.py` :

- 1 ligne/cycle, champs stables minimum (ts, symbol, run_id, decision.*, reasons)

  

Definition of Done

- backtest run complet sans crash

- logs lisibles, timestamps cohérents, no lookahead (au minimum structure du pipeline)

  

---

  

## 2) Phase 1 — Market safety verrouillée (pas de trading)

  

### Livrables

  

- `MARKET_OK / MARKET_DEFENSIVE / MARKET_NO_TRADE` **logués** (MarketAssessment + Decision)

- **Règle d’or (C0)** : hard return + `reasons=[NO_TRADE_RULE_OF_GOLD]` **unique**

- **Decision contract** : `Decision.target_exposure` obligatoire + mapping Phase 1 figé

- **Replay contract** : logs JSONL lisibles + `meta.run_id` obligatoire + replay parse OK

- **Funding events alignés** via schedule : `tick.funding_rate` non-null **uniquement** aux timestamps d’event

- **Cfg-only** : suppression de tout seuil/fenêtre/param “en dur” dans logique métier (market_filter/scores/features/cache)

  

Done = tests unitaires verts + logs/replay stables + aucun param caché.

  
  

Ordre exact

### Ordre exact (bloquant)

  

#### P1.1 Cfg-only + validation (pré-requis transversal)

  

- `config/schema.py` doit valider **types + ranges**.

- Toute valeur utilisée par la logique métier vient de `cfg`.

- Si une clé manque : `validate_config` échoue (zéro fallback silencieux).

  

Tests :

  

- config valide -> OK

- config avec champ manquant -> `validate_config` FAIL

  

#### P1.2 Market filter contract (cfg-only)

  

Implémenter/figer la signature :

  

- `evaluate_market(feats, scores, cfg) -> MarketAssessment`

  

Résultat attendu :

  

- `MarketAssessment.market_mode` ∈ {OK, DEFENSIVE, NO_TRADE}

- `MarketAssessment.reasons` = liste de `ReasonCode`

  

Tests unitaires :

  

- cas OK -> mode OK + reasons cohérents

- cas DEF -> mode DEF + reasons cohérents

- cas NO_TRADE -> mode NO_TRADE + reasons cohérents

  

#### P1.3 Règle d’or C0 (prioritaire, hard return)

  

À placer **tout en haut** de `evaluate_market`.

  

**3.4.1 Définition funding_extreme (figée, cfg-only)**

Choisir une option et la garder stable (changement = update SPEC) :

  

- Option A : `abs(funding_z_ewma) >= cfg.z_funding_extreme`

- Option B : `funding_percentile >= cfg.p_funding_extreme`

- Option C : `(A OR B)`

  

**3.4.2 Condition C0**

Si :

  

- `funding_extreme` (définition figée)

- `compression_score >= cfg.compression_high`

- `decorrelation_score >= cfg.decorrelation_high`

  

Alors :

  

- return immédiat `MARKET_NO_TRADE`

- `reasons = [NO_TRADE_RULE_OF_GOLD]` (unique)

- aucune autre reason ne peut s’ajouter sur ce return

  

Tests unitaires :

  

- règle d’or ON -> reason unique (liste de longueur 1) + hard return

- règle d’or ON -> aucun ajout ultérieur possible (assert)

  

#### P1.4 Mode défensif (hors C0)

  

Hors règle d’or :

  

- `MARKET_DEFENSIVE` si “conditions de risque” (framework “3 questions”) sont remplies

- sinon `MARKET_OK`

  

Contraintes :

  

- tous seuils/flags = cfg-only

- pas de “defaults” implicites

  

Tests unitaires :

  

- cas DEF -> DEF

- cas sinon -> OK

  

#### P1.5 Decision contract Phase 1 (pas de trading)

  

Ajouter/figer `Decision.target_exposure: float (0..1)`.

  

Mapping Phase 1 figé :

  

- `MARKET_NO_TRADE` => `Action.SKIP`, `target_exposure=0.0`

- `MARKET_DEFENSIVE` => `Action.HOLD`, `target_exposure=current_exposure` (Phase 1 : 0.0)

- `MARKET_OK` => `Action.HOLD`, `target_exposure=current_exposure` (Phase 1 : 0.0)

  

Règle Phase 1 :

  

- **aucune génération d’orders** (pas d’opportunity / pas d’allocator)

  

Tests unitaires :

  

- 3 tests mapping (OK/DEF/NO_TRADE) : action + exposure + reasons propagées

  

#### P1.6 Logs JSONL + replay contract (Phase 1)

  

Logs : 1 ligne/cycle, contient au minimum :

  

- `ts`

- `symbol`

- `meta.run_id`

- `meta.mode` (backtest/live)

- `decision.action`, `decision.market_mode`, `decision.target_exposure`

- `decision.reasons`

- `features_snapshot` (subset)

- `scores_snapshot` (subset)

  

Replay minimal :

  

- `replay.iter_cycles(path)` lit ligne par ligne

- vérifie `ts`, `symbol`, `meta.run_id`

- le reste opaque

  

Tests unitaires :

  

- générer ≥3 lignes -> replay parse OK

- run_id présent partout

  

---

  

#### P1.7 FundingSchedule minimal + funding events alignés

  

Support minimal Phase 1 :

  

- `funding_schedule_mode="fixed"`

- `funding_interval_hours=8`

- `funding_event_hours_utc=[0,8,16]`

  

Règles :

  

- `is_funding_event(ts_utc, schedule) -> bool`

- `tick.funding_rate` non-null **uniquement si** `is_funding_event=True`

- logs contiennent `meta.is_funding_event=True` quand funding_rate présent

  

Tests unitaires :

  

- `is_funding_event` vrai uniquement aux bons timestamps

- funding_rate null hors event

  

---

  

### Definition of Done (Phase 1)

  

- Tous les tests unitaires P1.1 → P1.7 sont verts

- Zéro “param en dur” dans market_filter/scores/features/cache (cfg-only respecté)

- Règle d’or : hard return + reason unique prouvé

- Logs + replay : stables, run_id présent, parse OK

- Funding events : alignés (funding_rate seulement aux events)

  

---

  

## 3) Phase 2 — Execution + ledger (vendable robuste)

  

### Livrables

  

- **Paper broker** exécute (simulation déterministe)

- **Ledger SQLite** persistant (audit + restart)

- **Idempotence** (aucun doublon d’orders malgré retries/crash)

- **Recovery** (restart-safe prouvé)

- **Préparation multi-leg Strategy v1** : intents/orders/fills portent `leg`, `symbol`, `venue`, `client_order_id`, et permettent de détecter une jambe seule

- **Kill switch drawdown** (STOPPING → STOPPED)

- **Commandes opérateur terminal** : `risk_off / stop / pause_entries / resume` + persistance + audit

- **Base “ops” fee asset (BNB = exemple spécifique)** (squelette), sans obligation live en Phase 2

- **Tests d’intégration obligatoires** (idempotence/recovery/kill switch)

  

### Ordre exact (bloquant)

  

#### P2.1 Interfaces execution (contrats figés)

  

- `execution/broker_interface.py` (Protocol)

- `ping()`

- `place_orders(list[OrderRequest]) -> list[OrderAck]`

- `cancel_order(client_order_id)`

- `sync_positions()`

- `get_balances()`

- `get_margin_ratio()` (optionnel)

- `execution/ledger.py` (SQLite)

- `seen(client_order_id) -> bool`

- `record_intent(req)`

- `record_ack(ack)`

- `record_fill(fill)`

- `load_open_orders()`

- `recover(broker)`

- `record_control_event(command, ts, source)`

- **SQLite schema + tables + migrations simples**

- `order_intents`, `order_acks`, `fills`, `control_flags`, `run_meta`

- Chaque record execution doit pouvoir porter :

- `strategy_version`

- `leg` (`SPOT` | `PERP` | `OPS`)

- `venue`

- `symbol`

- `client_order_id`

- `linked_intent_id` (pour relier les deux jambes d’un trade v1)

  

#### P2.2 Paper broker (simulation déterministe)

  

- Règle de prix **unique** (figée) pour remplir les orders (ex: mid/mark, à figer une fois)

- Modèles :

- `fees_model` (maker/taker)

- `slippage_model` (fixe/proportionnel)

- Funding :

- appliqué **uniquement** aux funding events (aligné au schedule du tick)

- Exécution déterministe :

- mêmes inputs tick+orders => mêmes acks/fills (hors seed explicite)

  

#### P2.3 PortfolioState.apply_exec (état portefeuille cohérent)

  

- Appliquer `fills` + mise à jour positions

- Calculs :

- `equity`, `pnl_net`

- `dd_daily`, `dd_global`

- `exposure`, `leverage` (si dispo)

- Tracking minimal :

- `open_orders` (si nécessaire pour recovery/paper parity)

  
  

#### P2.4 Idempotence (non négociable)

  

- `client_order_id` **déterministe**

- Bucket idempotence via `cfg.idempotence_bucket_sec`

- `ledger.seen()` bloque les doublons

- Log reason : `EXEC_IDEMPOTENT_DUPLICATE` quand un doublon est détecté/évité

  

  

#### P2.5 Recovery restart (simulation crash obligatoire)

  

Objectif : prouver “restart-safe”.

  

- Simuler crash dans la fenêtre critique :

- entre `record_intent` et `record_ack` (et/ou avant `record_fill`)

- Au restart :

- `ledger.recover(broker)` reconcilie intents/acks/fills

- **pas de double ordre**

- positions + open_orders cohérents

  

Tests d’intégration :

  

- crash intent/ack -> restart sans doublon + état cohérent

#### P2.6 Kill switch drawdown (STOPPING → STOPPED)

  

- Déclencheur : dépassement `dd_max_daily` ou `dd_max_global`

- Comportement :

- transition `BotState: RUNNING -> STOPPING`

- cancel-all + best-effort close (policy simple)

- transition finale `STOPPED`

- Audit :

- reason `KILL_DRAWDOWN_LIMIT`

- écrit dans logs + ledger/control

  

Tests d’intégration :

  

- dd breach -> STOPPING -> STOPPED (assert transitions + closes best effort)

  

#### P2.7 Control flags / commandes terminal (persistées + auditées)

  

- CLI `--command {risk_off|stop|pause_entries|resume}`

- Persistance :

- **SQLite** (`control_flags`) ou `runs/control/control.json` (choisir 1 et figer)

- Chaque commande :

- `record_control_event(...)` (ledger)

- log JSONL (audit)

  

Tests d’intégration :

  

- envoyer commande -> persist -> relire après restart -> effet conservé

  
  

#### P2.8 Ops fee asset (squelette, Phase 2 ; optionnel)

  

- Structure + hooks :

- `fee_asset_manager.maybe_replenish(...)` retourne soit vide soit `OrderRequest(tag=OPS_FEE_ASSET)`

- Pas d’exigence d’achat réel en Phase 2 (juste plumbing + idempotence + logs)

#### P2.9 Leg mismatch detector (pré-requis Strategy v1)

- Détecte les états dégradés :

- `spot_only`

- `perp_only`

- `notional_mismatch`

- `unknown_fill_state`

- `unknown_order_state`

- Produit une décision technique `repair_or_unwind_required`

- Tests d’intégration obligatoires :

- fill spot sans fill perp => état dégradé détecté

- fill perp sans fill spot => état dégradé détecté

- mismatch notionnel > seuil cfg => état dégradé détecté

- état inconnu au-delà de `cfg.max_unknown_order_state_sec` => STOPPING ou unwind selon policy

  

---

  

### Tests d’intégration (obligatoires, pack Phase 2)

  

- **Idempotence** : double décision OPEN (même bucket) -> **1 seul** ordre exécuté

- **Recovery** : crash intent/ack -> restart -> **pas de double ordre**, état cohérent

- **Leg mismatch** : jambe seule ou état inconnu -> détecté, logué, repair/unwind déclenché

- **Kill switch** : dd breach -> STOPPING -> STOPPED (cancel/close best effort)

- **No lookahead invariant** : cache/features/scores ne lisent pas `> ts` (assert) _(optionnel si déjà couvert Phase 1, mais recommandé)_

  

---

  

### Definition of Done (Phase 2)

  

- paper broker + ledger tournent end-to-end

- idempotence prouvée (test + logs reason si doublon)

- recovery restart prouvé (test crash intent/ack)

- états dégradés multi-leg prouvés (spot_only/perp_only/notional_mismatch)

- kill switch prouvé (test dd -> STOPPING -> STOPPED)

- commandes opérateur persistées + auditées (test)

- logs incluent refs minimales execution/ledger (client_order_id, intent/ack/fill counts)

---

  

## 4) Phase 3 — Opportunity + multi-paires + rotation (avec min-hold économique)

  

### Livrables

  

- **OPEN / CLOSE / ROTATE en paper** (end-to-end : orders → acks/fills → PortfolioState)

- **Strategy Contract v1 implémenté** : Spot + perpetual linéaire sur une même venue éligible, long spot + short perp, hedge en unités normalisées du sous-jacent (convention à valider)

- **Opportunity** carry / cash&carry nette, déterministe, testable, conforme SPEC 3.11

- **Min-hold économique prouvé** (MinCyclesGate + BreakevenGate)

- **Exits v1** (funding négatif, edge net négatif, basis/margin/hedge drift, timeout, market risk)

- **Crash regime flag** (désactive entrées, exits autorisés)

- **Drift / basis / hedge guard** obligatoire (spot requis en Strategy v1)

- **Policy “laisser finir sans ré-enchaîner”** (RISK_OFF / exits_only)

  

### Ordre exact (bloquant)

#### P3.0 Strategy Contract v1 binding

- Implémenter `strategy.version = "cash_carry_spot_perp_v1"`

- Scope v1 :

- `exchange_scope="same_venue_multi_adapter"`

- `spot_connector="<configured_spot_adapter>"`

- `perp_connector="<configured_linear_perp_adapter>"`

- `allowed_construction="long_spot_short_perp"`

- Interdits :

- pas de short spot

- pas de perp long pour funding négatif

- pas de cross-exchange

- pas de symbole sans spot + perp tradables

- Tests unitaires :

- symbole sans spot => `NO_TRADE`

- symbole sans perp => `NO_TRADE`

- funding négatif seul => aucune entrée v1

- `MARKET_DEFENSIVE` => aucune nouvelle entrée v1

  

#### P3.1 Opportunity minimal par symbole

  

- `strategy/opportunity.py` (ou module équivalent) :

- signal carry **net** conforme SPEC 3.11 :

- `expected_funding_gross_usd`

- `roundtrip_fees_usd`

- `roundtrip_slippage_usd`

- `risk_penalty_usd`

- `expected_net_edge_usd`

- `expected_net_edge_bps`

- funding attendu conservateur (`funding_haircut`, EWMA/median/predicted rate selon data dispo)

- **interdit** si `assessment.market_mode == MARKET_NO_TRADE`

- **interdit** si `assessment.market_mode == MARKET_DEFENSIVE` en v1

- retourne une intention simple : `OPEN / CLOSE / ROTATE / NONE`

- Tests unitaires obligatoires :

- `MARKET_NO_TRADE => aucun signal exploitable / NONE`

- `MARKET_DEFENSIVE => aucun OPEN`

- funding positif gross mais edge net < seuil => `NONE`

- funding négatif => `NONE` ou `CLOSE` si position existante selon exit rules

- signal stable sur inputs figés

  

#### P3.2 Allocator v1 (TargetPortfolio top-K conservateur)

- `strategy/allocator.py` :

- produit `TargetPortfolio` top-K à partir des opportunités v1 valides

- v1 démarre avec un univers restreint (BTC/ETH recommandé, SOL seulement après validation)

- paramètres cfg-only :

- `max_symbols_held`

- `rebalance_interval_min`

- `rotation_threshold`

- `cooldown_after_rotation_min`

- `max_symbol_notional_usd`

- `max_total_notional_usd`

- respecte cadence + seuil + cooldown + caps

- Tests unitaires :

- rebalance cadence respectée

- rotation bloquée si delta < threshold

- cooldown bloque une rotation trop tôt

- cap symbol/total bloque ou réduit correctement

  

#### P3.3 BreakevenGate + MinCyclesGate (min-hold économique)

  

Remplace l’idée “min_hold_minutes” par une logique économique.

  

- Données / features nécessaires (Phase 3) :

- `funding_events_since_open`

- `est_roundtrip_cost_usd` (fees+slippage estimés open+close)

- `est_close_now_pnl_net_usd`

- `breakeven_reached = (pnl_net >= cost * cfg.min_hold_fee_buffer_mult)`

- Règles (cfg-only) :

- **pas de rotation volontaire** si `funding_events_since_open < cfg.min_hold_cycles`

- **pas de rotation volontaire** si `breakeven_reached == False` (mode strict)

- exceptions : `STOPPING`, kills, `crash_regime`, `margin/basis guard`

- Tests unitaires obligatoires :

- 0 cycle → rotation bloquée

- 1 cycle mais pnl net < coûts → rotation bloquée

- `>= min_hold_cycles` et pnl net `>= cost*buffer` → rotation autorisée

  
  

#### P3.4 Diff engine (TargetPortfolio → orders OPEN/CLOSE/ROTATE)

  

- Composant “diff” :

- compare `portfolio.positions` vs `TargetPortfolio`

- émet des intents multi-leg v1 :

- OPEN = `spot_buy` puis `perp_short`

- CLOSE = `perp_close` puis `spot_sell`

- ROTATE = close source + open cible, jamais jambe nue volontaire

- respecte caps cfg-only : `max_exposure / max_leverage / max_positions`

- applique reduce_only si nécessaire sur CLOSE

- respecte `LIMIT IOC with slippage cap` en v1

- vérifie exchange filters avant émission d’ordre

- Tests unitaires :

- diff simple (0→1 position, 1→0, A→B) produit les bons ordres

- caps bloquent/limitent correctement

- OPEN génère les jambes dans le bon ordre

- CLOSE génère les jambes dans le bon ordre

- leg mismatch déclenche repair/unwind

  
  

#### P3.5 Exits (déterministes)

  

- `exit_funding_negative_hard`

- `exit_funding_negative_persistent`

- `exit_net_edge_decay`

- `exit_basis_hard`

- `exit_hedge_drift_hard`

- `exit_margin_guard`

- `exit_leg_mismatch`

- `exit_normalization` (retour à la normale des signaux, exit économique uniquement)

- `exit_timeout` (anti-zombie)

- `exit_market_risk` (rule_of_gold / crash / risk_off policy)

- Tests unitaires :

- chaque exit se déclenche sur condition figée

- un exit produit CLOSE (paper) et met à jour PortfolioState

- exits de sécurité ignorent min-hold

- exits économiques respectent min-hold sauf edge net négatif persistant

  
  

#### P3.6 Crash regime flag (cfg-only)

  

- Déclencheur déterministe (ex : vol/wicks/spread percentiles)

- Effet :

- `allow_open=False`, `allow_increase=False`

- exits autorisés

- reasons cohérentes (ex : `EXIT_MARKET_RISK` / `PERMISSION_OPEN_DISABLED`)

- Tests unitaires :

- flag ON → entrées bloquées, exits OK

  

---

  
  
  

#### P3.7 Drift / basis / hedge guard (Strategy v1)

  

- Spot requis en Strategy v1 :

- features : `basis`, `basis_percentile` et/ou `basis_z_ewma`, `hedge_drift_pct`, `liquidation_distance_pct` si dispo

- action selon cfg : `risk_off / reduce / stop`

- Si spot indisponible :

- symbole non tradable v1 + reason `DATA_CAPABILITY_MISSING`

- Tests unitaires :

- spot absent → `NO_TRADE` + reason

- hedge drift warn/hard déclenche l’action attendue

- basis hard déclenche l’action attendue

- liquidation distance trop faible déclenche CLOSE/STOPPING

  

---

  

### Definition of Done (Phase 3)

  

- Multi-paires stable : pas de rotation “h24” (rebalance + threshold + cooldown effectifs)

- Strategy Contract v1 respecté : long spot + short perp, aucun funding négatif exploité, aucun spot/perp manquant tradé

- Gates économiques prouvés (MinCycles + Breakeven) par tests

- Trades paper cohérents (orders→fills→PortfolioState)

- Partial fills / leg mismatch prouvés et audités

- Aucun trade/entrée quand `MARKET_NO_TRADE`

- Aucun OPEN quand `MARKET_DEFENSIVE` en v1

- Logs lisibles : décisions + raisons + ordres + fills + effets sur portfolio

  

---

  

## 5) Phase 4 — Calibration locale + reporting (réduction espace params)

  

### Livrables

  

- **Calibration locale** (grid search raisonnable) sur scope **validé** (périodes / symbols / granularité / source)

- **Résultats reproductibles** : `results.parquet`, `configs.parquet`, `manifest.json`

- **Reporting stable** : `trades.parquet`, `equity_curve.parquet`, `drawdown_curve.parquet`, métriques par symbol/période

- **Visualisations minimales** (export images) : equity + drawdown, heatmap année×symbol, scatter pnl vs durée

- **Shortlist configs “saines”** (ex : 10–80) + logs détaillés uniquement pour top-N

  

> Rappel (cohérent SPEC) : avant toute campagne Phase 4/5, **scope dataset validé par toi** : années/périodes, univers, granularité (1m/5m), source (Parquet/CSV ou builder).

  

### Ordre exact (bloquant)

  

#### P4.1 Dataset ingestion / builder (optionnel mais cadré)

  

- Si datasets déjà prêts : **lecture Parquet/CSV** + validation format minimal (SPEC §12.2)

- Si builder API :

- télécharge via API → normalise → stocke en **Parquet figé**

- funding events **alignés** via schedule (`meta.is_funding_event=True` quand `funding_rate` présent)

- produit `manifest.json` + checksum (hash des fichiers / scope / git hash)

- Tests minimaux :

- format + types ok

- funding events alignés (assert sur timestamps)

- no lookahead (ordre ts monotone)

  

#### P4.2 Grid search runner (calibration locale)

  

- Itère une grille de configs (fenêtres + thresholds “soft” + params opportunity/allocator si Phase 3 déjà en place)

- Exécution reproductible :

- seed figée si sampling

- `run_id` + `git_hash` + scope dans `manifest.json`

- Outputs obligatoires :

- `configs.parquet` : `config_id -> params`

- `results.parquet` : 1 ligne par (`config_id`, `symbol`, `période`) avec métriques clés

- `manifest.json` : run meta (scope, versions, schema)

- Logs :

- logs détaillés **uniquement** pour top-N configs (pour éviter un volume ingérable)

  

#### P4.3 Reporting (contract stable)

  

- Exports stables (Phase 4+) :

- `trades.parquet` (open/close, pnl, fees, durée, symbol, reasons)

- `equity_curve.parquet`

- `drawdown_curve.parquet`

- métriques agrégées par symbol/période (ex : PF, maxDD, turnover, hitrate, exposure moyen)

- Figures minimales (png/svg) :

- equity + drawdown

- heatmap année×symbol (return ou maxDD)

- scatter pnl vs durée

- timeline activations (rule_of_gold / defensive / crash) si dispo

  
  

#### P4.4 Shortlist “safe” (réduction espace params)

  

- Règle : on cherche **robustesse**, pas “PnL pur”

- Sélection :

- filtre hard (dd_max, stabilité, turnover raisonnable)

- conserve 10–80 configs “saines”

- Output :

- `shortlist.parquet` (config_id + raisons de sélection + métriques)

  

---

  

### Definition of Done (Phase 4)

  

- Campagne lancée sur un scope validé, **reproductible** (manifest complet)

- Fichiers outputs présents et cohérents : `results/configs/manifest + reporting parquet`

- Visualisations minimales générées

- **Shortlist 10–80 configs robustes** prête pour Phase 5 (validation globale)

  

---

  

## 6) Phase 5 — Validation globale 2019–2025 + Monte Carlo (robustesse, pas PnL pur)

  

### Livrables

  

- **Validation globale** multi-assets sur **2019–2025** (7 années) à partir de la shortlist Phase 4

- **Classement robuste** (survie/stabilité > PnL)

- **Monte Carlo “light” — 2 modes obligatoires** :

- **Mode A (default)** : bootstrap **par trade** (open→close)

- **Mode B** : bootstrap **par blocs** (régimes longs), **block_size_days=7**

- **Stress tests** (complément robustesse : slippage/gaps/latence)

- **Export final** :

- top-K configs “prod candidates”

- **preset `prod_safe`** + **fallback_safe** (config conservatrice)

- **Reproductibilité obligatoire** : `manifest.json` + outputs Parquet + snapshots config versionnés

  

> Avant campagne (bloquant) : scope validé par toi

> univers final (assets), années exactes, taille shortlist, **nb tirages MC**, granularité, source dataset.

  

---

  

### Ordre exact (bloquant)

  

#### P5.1 Validation runner (global)

  

- Exécute : **année × asset × config**

- Sorties Parquet stables :

- `results_global.parquet` (1 ligne par run élémentaire)

- `aggregates.parquet` (agrégats par config : moyennes, pires cas, stabilité)

- `manifest.json` (scope, git hash, versions, seeds, schema)

- Règles :

- strict **no lookahead** (hérite invariants SPEC §3.2)

- décisions/logs comparables (ReasonCodes stables)

- Indicateurs minimum (orientés robustesse) :

- maxDD, worst-year, stabilité inter-années, turnover, hitrate, exposure moyen,

- coût total fees+slippage,

- “time in risk_off / market_no_trade”

- Tests minimaux :

- reproductibilité (même seed/scope → mêmes outputs)

- cohérence des agrégats (sanity checks)

  

---

  

#### P5.2 Monte Carlo (light, **2 modes obligatoires**)

  

**Principe :** pas de tick-by-tick, pas de recalcul de décisions. On rééchantillonne des unités issues du backtest (Parquet figés).

  

**Inputs (contrat minimal) :**

  

- `trades.parquet` (Mode A, obligatoire) :

- `config_id`, `symbol`, `opened_ts`/`closed_ts` (ou `duration_ms`), `pnl_net_usd`

- `daily_pnl.parquet` ou `equity_curve.parquet` (Mode B, obligatoire) :

- `config_id`, `ts`, `pnl_net_usd` (ou `equity`)

  

**Mode A (default) — bootstrap par trade :**

  

- Tirer avec remise `N_trades` trades (open→close) et cumuler `pnl_net_usd` en ordre aléatoire

- Mesures :

- distribution `pnl_final` (p50/p10/p5/p1/p95)

- distribution `max_dd` (p95/p99)

- `P(max_dd > dd_max)` et `P(pnl_final < 0)`

  

**Mode B — bootstrap par blocs (régimes longs) :**

  

- `block_size_days = 7` (figé par défaut)

- Construire `block_pnl` (somme des PnL journaliers sur 7 jours), tirer `M_blocks` blocs et cumuler

- Mesures : identiques au Mode A

  

**Outputs (obligatoires, stables) :**

  

- `mc_results.parquet` (1 ligne par tirage) :

- `run_id`, `config_id`, `mode` (TRADE|BLOCK), `seed`, `pnl_final`, `max_dd` (+ optionnels)

- `mc_summary.parquet` (agrégats par config + mode) :

- percentiles p50/p10/p5/p1/p95, `P(max_dd > dd_max)`, `P(pnl_final < 0)`

- `manifest.json` :

- `run_id`, `git_hash`, `seed_base`, `n_draws`, `mode` (ou BOTH),

- `block_size_days` (si BLOCK), scope (années/assets), `config_ids`

  

---

  

#### P5.3 Stress tests (complément robuste)

  

- Objectif : casser les configs “trop fragiles”

- Scénarios (cfg-only) :

- slippage bruité (x1.2/x1.5/x2)

- gaps simulés / data gaps (déclenchement reason `DATA_GAP_DETECTED`)

- latence simulée / timestamps décalés (si pertinent en paper-live)

- Outputs :

- `stress_results.parquet` + flags `fails_survival`

- Règle : une config qui échoue un stress “survie” sort de la shortlist finale

  

---

  

#### P5.4 Sélection finale + export presets

  

- Sélection **sur contraintes de survie** :

- respecte dd_max / stabilité / worst-case acceptable

- pas de dépendance à 1 année/1 asset

- Exports :

- `presets/prod_safe.yaml` (conservateur)

- `presets/fallback_safe.yaml` (encore plus safe)

- `topk.parquet` (configs candidates + justification)

- Versioning :

- presets taggés (git tag) + manifest attaché

  

---

  

### Definition of Done (Phase 5)

  

- Validation 2019–2025 multi-assets terminée, outputs Parquet + manifest présents

- Monte Carlo **2 modes (TRADE + BLOCK 7j)** exécutés, `mc_results.parquet` + `mc_summary.parquet` présents

- Stress tests exécutés, configs fragiles éliminées

- **Top-K + `prod_safe` + `fallback_safe` exportés**, justifiés et reproductibles

- Paramètres/presets **versionnés** (pas de “best params” non traçables)

---

  

## 7) Phase 6 — Live runner + paper-live + Telegram + fee asset manager optionnel (passage réel sans changer le core)

  

### Livrables

  

- **Live DataSource + Broker par venue éligible** conformes aux **mêmes contrats** (SPEC §6.2 / §6.3)

- **Paper-live 48h minimum par profil** (données live + exécution paper) **sans crash** + restart-safe

- **Passage live** (execution réelle) **sans modifier le core engine** (seul `Broker` change)

- **Telegram pilotage** (contrat commandes + audit) (SPEC §15)

- **Fee asset manager** optionnel (OPS séparées, idempotence ; BNB seulement profil Binance autorisé) (SPEC §3.10 + §11)

- **Margin guard** obligatoire pour toute activation live (sinon blocked) (SPEC §9.1)

  

> Avant Phase 6 : Phase 2 (ledger/idempotence/recovery) et Phase 3 (orders paper cohérents) doivent être “Done”.

  

---

  

### Ordre exact (bloquant)

  

#### P6.1 Live DataSource + Live Broker (contrats identiques)

  

- Implémente :

- `data/adapters/<venue>_live_datasource.py` : `capabilities()`, `get_funding_schedule()`, `stream(clock)`

- `execution/adapters/<venue>_broker.py` : implémentation `Broker` (paper/live selon mode)

- Exigences :

- mêmes signatures/DTO que backtest/paper (parité pipeline, SPEC §2.1)

- `capabilities()` reflète le réel (has_spot/has_oi/has_margin/bid_ask, etc.)

- funding schedule récupéré/déduit proprement (pas “choisi stratégie”)

  

---

  

#### P6.2 Paper-live 48h (données live + broker paper)

  

- Setup :

- `runner_mode=LIVE` + `execution_mode=PAPER`

- dataset live streamé, fills simulés via paper broker

- Critères 48h (obligatoires) :

- **0 crash**

- **restart-safe** (redémarrage → état cohérent, pas de divergence majeure)

- **0 double entry** (idempotence prouvée)

- funding events appliqués correctement (tick.funding_rate réservé au règlement, observation distincte, ledger dédupliqué)

- logs JSONL + replay OK + métriques/alerting minimum

- Tests / preuves :

- test d’intégration “crash & restart” en conditions live (au moins 1 reboot contrôlé)

- vérification ledger : intents/acks/fills cohérents, aucun doublon

  

---

  

#### P6.3 Telegram (pilotage + audit)

  

- Implémente le contrat SPEC §15 :

- config `telegram.enabled/bot_token/allowed_chat_ids/...`

- commandes : `/status /run /risk_off /pause_entries /resume /stop /help`

- Exigences :

- auth stricte par `allowed_chat_ids`

- chaque commande : ReasonCodes + audit ledger/control + log JSONL

- rate limit minimal

  

---

  

#### P6.4 Fee asset manager (OPS fees) — optionnel, selon capability

  

- Implémente SPEC §12 :

- check balances

- place ordre OPS_FEE_ASSET (SPOT) uniquement si capability vérifiée, sous le seuil du profil ; OPS_BNB est le cas spécifique Binance

- idempotence via `client_order_id` dédié + ledger

- Règles :

- pas d’achat en `STOPPING`

- comportement en `RISK_OFF` conforme au SPEC (par défaut : pas d’achat, configurable)

  

---

  

#### P6.5 Margin guard / basis guard (gate live obligatoire)

  

- Si `capabilities().has_margin == True` :

- active `margin_ratio_min` et action associée (STOPPING) (SPEC §9.1)

- Sinon :

- stub explicite + ReasonCode `DATA_CAPABILITY_MISSING` ; paper/recherche peuvent rester dégradés, toute nouvelle entrée réelle est bloquée tant que la marge/liquidation n'est pas vérifiable

  

---

  

#### P6.6 Passage live (exécution réelle)

  

- Switch :

- `execution_mode=LIVE`

- Exigences :

- **hard limits verrouillés** (cfg) + monitoring/alerting activé

- mêmes ticks ⇒ mêmes décisions (hors fills), core inchangé (SPEC §2.1)

- runbook opérateur minimal : stop/risk_off/recovery

  

---

  

### Definition of Done (Phase 6)

  

- **Paper-live 48h minimum validé par profil** (preuves : logs + replay + ledger sans doublons + reboot OK)

- Telegram opérationnel et audité

- Fee asset manager opérationnel et idempotent si applicable, sinon explicitement désactivé

- Passage live effectué **sans modification du core engine** (seul broker/execution_mode change)

---

  

## 8) Déploiement, distribution client & production readiness

Contrats détaillés :

- [`docs/DEPLOYMENT_CONTRACT.md`](docs/DEPLOYMENT_CONTRACT.md)
- [`docs/IP_PROTECTION_CONTRACT.md`](docs/IP_PROTECTION_CONTRACT.md)

### Livrables

- Image Docker **versionnée** et reproductible.
- Export **tar.zst** offline, code source non livré.
- Coeur critique compilé, source sensible absent du package prod.
- Watermark package/client.
- Installer client **1 commande**.
- `.env.example` complet.
- Licence online + anti-partage + révocation.
- Délivrance post-paiement : BTCPay -> order -> licence -> lien/email.
- Staging et prod séparés.
- CI GitHub Actions : lint, format, typecheck, tests, build, Docker smoke.
- Security gates : secret scan, dependency scan, code scan, Docker scan.
- IP gates : source absent, pas de `.git`, pas de tests, pas de `.env`, watermark enregistré.
- Supabase : migrations, seed, RLS, backups, restore drill.
- Workers séparés : API licence, webhook paiement, delivery, ops cron.
- Monitoring : Sentry/logs/uptime/alertes.
- Rollback documenté et testé sur staging.

---

### Ordre exact (bloquant)

#### D8.1 GitHub & CI gates

- Branches : `main`, `feature/*`, `fix/*`, `experiment/*`.
- Commits atomiques, release taguée.
- GitHub Actions :
  - lint ;
  - format check ;
  - typecheck ;
  - unit tests ;
  - integration tests critiques ;
  - build package ;
  - build Docker ;
  - Docker smoke test.
- `.env.example` vérifié contre les variables obligatoires.

---

#### D8.2 Security gates

- Secret scanning GitHub + scan local avant push.
- Dependabot alerts/security updates.
- CodeQL ou équivalent.
- Docker Scout ou Trivy sur image finale.
- `GITHUB_TOKEN` en permission minimale.
- Actions tierces pinées ou explicitement contrôlées.
- Aucun secret dans repo, logs, artefacts ou archives.

---

#### D8.3 Dockerisation (runtime vendable)

- `Dockerfile` prod multi-stage.
- Process non-root.
- Healthcheck.
- `docker-compose.yml` local/client.
- Volumes persistants :
  - `runs/` (logs, replay, reports)
  - `ledger/` (SQLite)

Objectif : reboot-safe + audit conservé.

---

#### D8.4 Export distribution (code non livré)

- Build/tag :
  - `docker build -t funding-bot:VERSION .`
- Export :
  - `docker save funding-bot:VERSION | zstd -19 -o funding-bot-VERSION.tar.zst`
- Install client :
  - `chmod +x install.sh && ./install.sh`
- `install.sh` demande :
  - `LICENSE_KEY`
  - `<VENUE>_API_KEY` (si requis)
  - `<VENUE>_API_SECRET` (si requis)
  - Telegram optionnel
- `install.sh` génère `INSTANCE_ID`, écrit `.env`, lance `docker compose up -d`.

---

#### D8.5 Protection IP / anti-reverse pragmatique

- Le package prod ne promet jamais “reverse impossible”.
- Objectif : reverse coûteux, fuite traçable, usage révocable.
- Coeur stratégie/exécution compilé via Nuitka ou Cython.
- PyInstaller seul interdit comme protection IP.
- Image prod sans :
  - source `.py` sensible ;
  - `.git` ;
  - tests ;
  - notebooks ;
  - datasets privés ;
  - `.env` ;
  - artefacts build.
- Watermark obligatoire :
  - `PACKAGE_ID`
  - `BUILD_ID`
  - version
  - commit hash
  - order/licence hash non réversible
  - SHA256 archive
- Leak response documentée : identifier -> révoquer -> désactiver download version -> rebuild.

---

#### D8.6 Supabase DB

- Migrations sous `infra/supabase/migrations/`.
- Seed minimal sans secret.
- Tables minimum :
  - `licenses`
  - `orders`
  - `audit_events` recommandé avant prod.
- `orders.btcpay_invoice_id` unique pour idempotence.
- RLS activée sur tables exposées.
- `service_role` uniquement serveur.
- Backups documentés.
- Restore drill validé avant prod.
- PITR recommandé si la perte maximale acceptable est inférieure à 24h.

---

#### D8.7 Licence service + paiement

- Service FastAPI sur Render ou équivalent.
- Endpoints minimum :
  - `POST /v1/verify`
  - `POST /v1/order/create`
  - `GET /v1/order/status`
  - `POST /v1/btcpay/webhook`
- Statuts licence :
  - `ok`
  - `ok_admin`
  - `revoked`
  - `expired`
  - `overused`
  - `not_found`
- Réaction bot :
  - `ok` / `ok_admin` -> continue
  - unreachable dans grace -> stop nouvelles entrées
  - unreachable hors grace -> stop
  - KO licence -> `RISK_OFF`, close best effort, stop

---

#### D8.8 Workers séparés

- `license-api` : verify/order status/health.
- `payment-webhook` : BTCPay + idempotence.
- `delivery-worker` : email + lien expirable + licence.
- `ops-cron` : expirations, audits, backup checks.

Le `/v1/verify` ne doit jamais dépendre d’un email lent ou d’un webhook bloqué.

---

#### D8.9 Environnements

- **Local** : docker-compose, `.env`, replay/paper.
- **Staging** : même topologie que prod, paper 24/7, alerting actif.
- **Prod** : compte/sous-compte dédié par venue et entité éligibles, clés séparées, paramètres verrouillés.
- Passage live :
  - `MODE=paper` par défaut ;
  - `PAPER_MIN_SECONDS=172800` ;
  - confirmation explicite `Switch to LIVE? (y/N)`.

---

#### D8.10 Monitoring, backups & rollback

- Sentry FastAPI.
- Logs structurés.
- Endpoint `/health`.
- Uptime monitor.
- Alertes Telegram/email.
- Backup Supabase + procédure restore.
- Rollback Render documenté.
- Rollback image client via `CURRENT_DOWNLOAD_VERSION`.
- Migrations DB forward-only, correction explicite si incident.

---

### Definition of Done (Déploiement)

- Installation client “1 commande” prouvée.
- Image versionnée + export tar.zst installable offline.
- CI verte : lint, typecheck, tests, build, Docker smoke.
- Secret scan, dependency scan, code scan et Docker scan passés.
- IP gate passé : pas de source sensible, pas de `.git`, pas de tests, pas de `.env`.
- Watermark package/client enregistré côté serveur.
- Migrations, seed, RLS et `.env.example` validés.
- Staging 24/7 paper avec alertes.
- Licence invalidée -> `RISK_OFF` -> close best effort -> stop.
- Paiement prouvé : webhook -> order fulfilled -> licence -> lien/email.
- Backup + restore drill documentés.
- Rollback testé sur staging.

  

---

  

## 9) Checklist de handoff (changer de chat / passer à un autre modèle)

  

Toujours fournir :

  

- `SPEC.md`

- `ROADMAP.md`

- `docs/STRATEGY_CONTRACT_V1.md`

- `docs/DEPLOYMENT_CONTRACT.md`

- `docs/IP_PROTECTION_CONTRACT.md`

- `docs/VISION.md`

- `docs/FEATURES.md`

- ZIP/repo à l’instant T

- état actuel : phase en cours + tickets ouverts + tests rouges/verts


## Addendum — tickets transversaux obligatoires (2026-12-10)

| Phase | Ticket | Livrable / gate |
|---|---|---|
| -1 | R-01 | Revue SPEC et contrat adaptateur ; conventions base/notionnel, horizon et unités validées avant code ; source et version fixées. |
| 0 | P0-A | InstrumentKey, PairKey, VenueProfile, normalisation USD/quote/FX, fixtures 2 venues ; une paire spot/perp same-venue ; rejet mismatch/multiplicateur/metadata inconnus. |
| 0 | P0-B | Observation/schedule/settlement séparés, as-of, données figées, golden funding 1/2/4/8h et changement d'intervalle. |
| 1 | P1-A | Lifecycle monitor, eligibility/capability registry, blocage entrée sur inconnue/suspension/delist ; replay point-in-time. |
| 1 | P1-B | Crowding features en shadow/offline uniquement, identités exactes, ratios typés, aucune valeur manquante = 0. |
| 2 | P2-A | PaperBroker déterministe : IOC, frais, slippage, partial fills, hedge repair, crash et déduplication ; ledger multi-venue namespace. |
| 2 | P2-B | Spike NautilusTrader vs SDK officiel minimal (une venue éligible + fixtures seconde venue), simulation offline des règlements et tests de transport. Ne pas adopter si invariants/licence ou simplicité échouent. |
| 3 | P3-A | Edge sur horizon H, couverture normalisée, min-hold cohérent, capacité et coût de capital par venue. |
| 4 | P4-A | Alphalens-inspired economic labels, IC, quantiles et ablation ; QuantStats daily returns (365 si crypto quotidien complet) ; manifest versionné. |
| 5 | P5-A | Walk-forward/holdout purgé, stress, MC par trades/blocs, gates et coût du sur-filtrage ; dataset scope validé par décideur avant toute campagne. |
| 6 | P6-A | Choisir le premier profil réellement autorisé, tests de réconciliation/funding/fees/marge, paper 48h+ et kill tests ; approbation explicite avant live. Ajouter une autre venue uniquement avec le même pack. |
| 6+ | P6-B | V2 scanner global read-only après stabilité V1 ; V3 cross-venue nécessite nouvelle décision produit et SPEC. |

HFTBacktest / ABIDES ne font pas partie des tickets Funding. Aucun benchmark de rentabilité ou de performance de packages n'est revendiqué à ce stade. Voir protocole détaillé dans docs/RESEARCH_INTEGRATION_AUDIT.md.


## Contrats individuels — matrice de réalisation obligatoire

Voir [MODULE_INDEX](docs/specs/MODULE_INDEX.md) et ses tests identifiés. Ajouter aux tickets transversaux ci-dessus ; pas de phase indépendante ni microservice supplémentaire par module.

| Phase | Modules / livrables | Gate de sortie |
|---|---|---|
| -1 | BenchmarkProtocol et revue conventions | Contrats et conventions ouvertes approuvés ; scope dataset non implicite. |
| 0 | ExchangeAdapter interfaces, InstrumentRegistry, CapabilityRegistry types, FundingEngine event types, CollateralEngine FX/units | EA-01, IR, CR types, FU schedule/as-of, CO fixtures sur deux profils synthétiques. |
| 1 | CapabilityRegistry, InstrumentLifecycleEngine, CrowdingEngine shadow, LiquidityEngine filters, CounterpartyRiskEngine contrat | LC/CR tests, CW missing/shadow, LI freshness, no entry sur inconnue obligatoire. C0 identique. |
| 2 | ExchangeAdapter/PaperBroker, FundingEngine settlements, FeeEngine, CollateralEngine reservations, MarginAndLiquidationEngine, HedgeEngine, LiquidityEngine fills | EA/FU/FE/CO/MA/HE/LI golden et crash/replay ; B1/B2/B3/B7 offline. SDK vs Nautilus, choix conditionnel. |
| 3 | Opportunity/Allocator, FundingEngine H, HedgeEngine, CounterpartyRiskEngine, Liquidity/Fee/Margin/Collateral | CP caps/reserve, edge et horizon net, tests capacity et sécurité ; aucune rotation violant caps. |
| 4 | FactorValidationEngine, PerformanceEngine, CrowdingEngine | FV/PE et B4/B6 après validation explicite du dataset ; pas de package live. |
| 5 | BenchmarkProtocol, ablation OOS et promotion | KEEP/SKIP/INCONCLUSIVE justifiés ; crowding reste OFF/SHADOW si non approuvé. |
| 6 | Pack d'admission par profil | B8 + licences + preuves exactes venue, paper >=48h, reboot/reconcile, autorisation explicite. |

Chaque ticket doit référencer les IDs de tests, source/commit, fixtures, output et DoD. Aucun benchmark n'est considéré réussi sur la base de ce document.
