# SPEC.md — Funding Bot (source de vérité)

> **Révision documentaire 2026-12-10 — V1 multi-venues (same-venue).** Le choix produit est un core exchange-agnostic, sans plateforme imposée. Le contrat détaillé [EXCHANGE_ADAPTER_CONTRACT.md](docs/EXCHANGE_ADAPTER_CONTRACT.md) fait partie du SPEC et précise les interfaces, les unités, les capacités et les gates. Le [rapport d'audit des intégrations](docs/RESEARCH_INTEGRATION_AUDIT.md) distingue décisions, candidats et tests non exécutés. Les références Binance restantes sont des exemples historiques ou des options propres à cet adaptateur, jamais des règles universelles. Aucune venue n'est activée par défaut en live. Les corrections de conventions hedge/horizon sont proposées pour validation avant implémentation ; aucun seuil non calibré n'est promu.

  

## 0) Statut du document

  

Ce fichier est le document canonique. Il définit la direction produit, les invariants non négociables, les contrats, les conventions figées, la définition de “Done” par phase, le déploiement client et la readiness production.

  

Règle absolue : toute modification de comportement, d’interface ou de convention doit d’abord être écrite ici, puis implémentée.

  

---

  

## 1) Objectif produit

  

### 1.1 Ce que le produit doit permettre

  

- Backtester et valider une stratégie de carry / cash & carry en environnement reproductible, multi-paires, multi-années, avec reporting et visualisations.

- Faire du paper-live (données réelles, exécution simulée) avec robustesse (idempotence, recovery, kill switch).

- Passer en live (exécution réelle) en gardant exactement le même pipeline et les mêmes décisions (parité totale, hors fills).

- Être vendable côté client :

- installation simple,

- code source non livré (image Docker / tar.zst, coeur critique compilé),

- contrôle licence + révocation,

- watermark package/client,

- commandes terminal et Telegram pour piloter / arrêter.

  

### 1.2 Ce que le produit ne fait pas

  

- Prédiction directionnelle (tops/bottoms).

- Décision ML/IA dans le moteur (autorisé uniquement pour analyse offline, pas pour décider).

- “Choisir arbitrairement” des funding intervals : le funding schedule est une propriété du contrat/venue (configurée ou détectée), jamais un choix “stratégie”.
- Le produit n’est pas conçu pour maximiser un PnL court terme, mais pour maximiser la survie, la stabilité et la capturabilité du funding dans le temps.
  

---

  

##  2) Doctrine (non négociable)

### 2.1 Un pipeline unique, parité totale

Le pipeline est **strictement identique** en backtest, paper-live et live.

Seules les implémentations suivantes peuvent différer :

- **Clock**
    
- **DataSource**
    
- **Broker** (paper vs live)
    

Toutes les autres couches sont **communes et partagées** :

- features
    
- scores
    
- market_filter
    
- risk
    
- decision
    
- ledger
    
- portfolio
    
- observability (logs, replay)
    

👉 Aucune logique métier ne doit diverger entre backtest, paper et live.  
La parité est une contrainte produit absolue.

---

### 2.2 Déterminisme, tick-driven et audit

Le **moteur de décision** est **déterministe** et **piloté exclusivement par des ticks explicites**.

À **tick donné (`ts`)**, avec les mêmes données d’entrée :

- les mêmes features sont calculées,
    
- les mêmes scores sont produits,
    
- la même décision est prise.
    

👉 Le déterminisme s’applique **au moteur de décision**.  
L’exécution live (fills, latence, slippage) peut varier, mais reste **auditée, idempotente et traçable**.

Il n’existe **aucune décision implicite**, continue ou “entre deux états”.

Chaque décision :

- est expliquée par des **ReasonCodes stables** (aucun texte libre),
    
- est rattachée à un **timestamp précis**,
    
- est **loguée systématiquement**, même en l’absence d’action (HOLD / SKIP).
    

Le modèle **tick-driven** est non négociable car il garantit :

1. **Déterminisme du moteur**  
    Même tick + mêmes données ⇒ même décision.
    
2. **Auditabilité complète**  
    Chaque décision est traçable, explicable et rejouable a posteriori.
    
3. **Absence de lookahead**  
    Le pipeline interdit toute lecture de données futures par construction.
    
4. **Parité backtest / paper / live**  
    Le live est une succession de ticks réels ; le backtest reproduit exactement ce flux.
    
5. **Replay exact**  
    Le comportement du bot peut être rejoué “tick par tick” à partir des logs.
    

L’observabilité est donc **vendable** :

- logs JSONL stricts (1 ligne par tick),
    
- replay déterministe,
    
- capacité de preuve en cas d’incident, de litige ou d’audit client.
    

**Objectif fondamental** :  
assurer la **survie**, éviter les **zones dangereuses**, et **prouver chaque décision**, avant toute recherche d’edge ou de performance.

Le tick est l’**unité atomique du moteur**.  
Toute décision, évaluation du risque, transition d’état ou écriture de log est déclenchée **exclusivement par un tick**.

---

### 2.3 Construction incrémentale et tests à chaque ajout

Règle obligatoire :

- chaque ajout est développé comme une **vertical slice testée**,
    
- aucun code “future” n’est utilisé sans tests,
    
- tout ajout implique **au minimum des tests unitaires**, et des tests d’intégration si nécessaire.
    

---

### 2.4 Règle de collaboration (anti-cafouillage)

Avant toute campagne de backtest, validation ou calibration, l’implémenteur doit demander explicitement le **scope dataset** au décideur :

- années exactes (ex : 2019 complet, ou 6 mois),
    
- univers de symboles,
    
- granularité (1m / 5m),
    
- source (CSV/Parquet local ou génération via API).
    

👉 Sans validation explicite de ce scope, **aucune campagne n’est lancée**.

---

### 2.5 Obligation d’explication

Chaque module ou fonctionnalité ajoutée doit être accompagné d’une explication claire (PR, commit message ou note de dev) précisant :

- à quoi cela sert,
    
- quel invariant du SPEC est respecté,
    
- quels tests couvrent l’ajout,
    
- quels outputs ou logs sont impactés.

---

  

## 3) Invariants hard rules (non négociables)

  

### 3.1 Cfg-only (zéro fallback silencieux)

  

Aucune fonction de logique métier ne doit contenir de seuils “par défaut” cachés.

- Toute valeur de seuil / fenêtre / paramètre doit venir de `cfg` et être validée par `config/schema.py`.

- Si une valeur manque : `validate_config` échoue. Jamais de fallback dans `market_filter`, `scores`, `features`, `risk`.

  

### 3.2 No lookahead (interdit de voir le futur)

  

Tick à `ts` : cache peut être mis à jour avec des données ≤ ts uniquement.

- Calcul features/scores à `ts` : lecture strictement ≤ ts.

- Backtest clock : event stream garantit l’ordre strict du temps.

  

### 3.3 Funding = événements alignés (jamais une “bougie funding”)

  

- tick.funding_rate est non-null uniquement aux timestamps de funding event pour le symbole (schedule).

- Le prix/volume/OI peuvent être échantillonnés au pas de tick (1m/5m).

  

### 3.4 Règle d’or (C0) : hard return, reason unique

  

Règle d’or = condition strictement déterministe basée sur 3 inputs :

- funding_extreme (définition figée)

- compression_high (score + seuil)

- decorrelation_high (score + seuil)

- Si règle d’or déclenchée :

- return immédiat `MARKET_NO_TRADE`

- `reasons = [NO_TRADE_RULE_OF_GOLD]` (unique)

- aucune reason additionnelle ne doit apparaître sur ce return

  

#### 3.4.1 Définition funding_extreme (figée, cfg-only)

Choisir **une** des 3 options et ne plus la changer sans update du SPEC :

  

- Option A : `abs(funding_z_ewma) >= cfg.z_funding_extreme`

- Option B : `funding_percentile >= cfg.p_funding_extreme`

- Option C : `(A OR B)`

  

#### 3.4.2 Condition règle d’or (C0)

Règle d’or = condition strictement déterministe basée sur 3 inputs :

  

- `funding_extreme` (définition figée ci-dessus)

- `compression_score >= cfg.compression_high`

- `decorrelation_score >= cfg.decorrelation_high`

  

Si règle d’or déclenchée :

  

- return immédiat `MARKET_NO_TRADE`

- `reasons = [NO_TRADE_RULE_OF_GOLD]` (unique)

- aucune reason additionnelle ne doit apparaître sur ce return

  

#### 3.4.3 Mode défensif (Phase 1)

Hors règle d’or :

  

- `MARKET_DEFENSIVE` si “conditions de risque” (framework “3 questions”) sont remplies

- sinon `MARKET_OK`

  

Note : le framework “3 questions” est autorisé, mais **tous les seuils/flags restent cfg-only** (aucun fallback silencieux).

  
  

### 3.5 Action ≠ BotState

  

- Action = acte d’exécution (OPEN/CLOSE/HOLD/ROTATE/SKIP).

- STOPPING / RISK_OFF = états machine (BotState).

- Les transitions d’état ne sont pas des “actions”.

  

### 3.6 Decision contract : target_exposure obligatoire

  

- `Decision.target_exposure: float` (0..1) est obligatoire même si Phase 1 ne trade pas.

- Mapping Phase 1 figé :

- `MARKET_NO_TRADE` => `Action.SKIP`, `target_exposure=0.0`

- `MARKET_DEFENSIVE` => `Action.HOLD`, `target_exposure=current_exposure` (Phase 1 : 0.0)

- `MARKET_OK` => `Action.HOLD`, `target_exposure=current_exposure` (Phase 1 : 0.0)

- Propagation reasons : `decision.reasons` inclut les raisons marché (market_filter) + microstructure + risk/cooldown.

  

Phase 1 : aucune génération d’orders (pas d’opportunity / pas d’allocator), uniquement `HOLD` / `SKIP`.

### 3.7 Ledger SQLite obligatoire en paper/live

  

- Ledger = SQLite uniquement (transactionnel).

- Ledger = idempotence + recovery + audit.

- Jamais un ledger JSON.

  

### 3.8 Multi-paires : pas de rotation chaotique

  

- La réallocation est une décision de portefeuille (TargetPortfolio).

- Le bot ne “tourne” pas en continu : rebalance cadence + rotation threshold + cooldown + **min-hold économique (break-even)**.

  

### 3.9 Risk-Off / Stop : séparation stricte

  

- RISK_OFF : interdire open/rotate/increase, close autorisé (best effort / exits selon policy).

- STOPPING : cancel + best effort close-all + arrêt.

- “Laisser finir sans ré-enchaîner” = RISK_OFF + entrées interdites + closes selon policy.

  

### 3.10 Fee asset manager optionnel : opérations séparées des trades

  

- Les achats d'actif de frais sont des ops, pas des trades de stratégie. BNB est uniquement l'exemple Binance ; le module est désactivé si capability non vérifiée.

- Respectent idempotence, logs, ledger.

### 3.11 Strategy Contract v1 — cash & carry spot/perp

Le contrat stratégique v1 est canonique. La traçabilité détaillée des sources et recommandations est conservée dans `docs/STRATEGY_CONTRACT_V1.md`.

#### 3.11.1 Scope v1

La stratégie v1 est strictement :

- exchange cible : aucune venue imposée ; profil vérifié par venue, entité, résidence, catégorie de client et produit ;
- marchés : Spot + perpetual linéaire sur une même venue éligible ;
- construction : **long spot + short perpetual** ;
- hedge : cible historique notionnelle 1.0, à corriger avant implémentation vers couverture en unités normalisées du sous-jacent (voir §3.11.7 et contrat adaptateurs) ;
- exploitation : uniquement du funding positif net ;
- aucune stratégie funding négatif, cross-exchange, DEX/CEX, perp/perp ou short spot en v1.

Un symbole est tradable uniquement si le spot et le perp correspondants sont disponibles, actifs, filtrés par les contraintes exchange, et reliés au même sous-jacent.

#### 3.11.2 Convention funding

Convention retenue :

```text
funding_rate > 0
=> longs perpetual paient shorts perpetual
=> long spot + short perp peut recevoir le funding

funding_rate < 0
=> shorts perpetual paient longs perpetual
=> la position v1 paie le funding
```

Le bot n'ouvre jamais une position v1 uniquement parce que `funding_rate > 0`. L'ouverture exige un edge net attendu positif après coûts, pénalités et buffer.

#### 3.11.3 Opportunity score v1

Formule contractuelle :

```text
expected_funding_gross_usd =
    sum(expected_perp_notional_usd[k] * conservative_expected_funding_rate[k]
        for k in eligible_settlements_in_holding_horizon)

roundtrip_fees_usd =
    spot_entry_fee_usd
  + perp_entry_fee_usd
  + perp_exit_fee_usd
  + spot_exit_fee_usd

roundtrip_slippage_usd =
    spot_entry_slippage_usd
  + perp_entry_slippage_usd
  + perp_exit_slippage_usd
  + spot_exit_slippage_usd

risk_penalty_usd =
    basis_risk_penalty_usd
  + liquidity_penalty_usd
  + volatility_penalty_usd
  + funding_flip_penalty_usd

expected_net_edge_usd =
    expected_funding_gross_usd
  - roundtrip_fees_usd
  - roundtrip_slippage_usd
  - risk_penalty_usd
  - cfg.safety_buffer_usd
```

Entry autorisée uniquement si :

```text
expected_net_edge_usd >= cfg.min_expected_net_edge_usd
expected_net_edge_bps >= cfg.min_expected_net_edge_bps
```

Le funding attendu doit être conservateur. Il ne doit pas être un simple `current_funding_rate` non haircuté. Le calcul est défini sur un horizon explicite H (nombre de règlements et échéance), connu à t, cohérent avec le min-hold économique. Distinguer estimation du prochain paiement, cumul attendu, financement encaissé et coût aller-retour ; ne jamais extrapoler mécaniquement un taux instantané. Le choix de H et du modèle conservateur reste à calibrer. Les pénalités de risque ne sont pas des dépenses comptables réalisées.

#### 3.11.4 Entry rules v1

Une entrée v1 est autorisée seulement si toutes les conditions sont vraies :

- `bot_state == RUNNING`
- `market_mode == MARKET_OK`
- `data_integrity == OK`
- symbole dans l'univers tradable v1
- spot et perp actifs côté exchange
- funding schedule valide et non ambigu
- hors fenêtre no-trade autour du funding event
- edge net attendu supérieur aux seuils config
- liquidité, spread et slippage estimés valides
- margin buffer valide
- aucun état dégradé existant
- aucun cooldown actif

Règle v1 :

```text
MARKET_DEFENSIVE => aucune nouvelle entrée
MARKET_NO_TRADE  => aucune entrée, aucune augmentation
```

#### 3.11.5 Execution sequence v1

Ouverture :

```text
1. BUY spot
2. vérifier fill spot
3. SELL/SHORT perp pour le notional exécuté
4. vérifier hedge drift
```

Fermeture :

```text
1. CLOSE perp short
2. vérifier fill perp
3. SELL spot résiduel
4. vérifier flat
```

Raison : une jambe `spot_only` temporaire est moins dangereuse qu'une jambe `perp_only`, car elle ne porte pas de risque de liquidation futures.

Ordres v1 recommandés :

```text
LIMIT IOC avec prix agressif borné par slippage cap
```

Maker pur et market pur sont interdits tant qu'ils n'ont pas été validés explicitement par update du SPEC.

#### 3.11.6 Partial fills et états dégradés

Une position avec une seule jambe ou un mismatch matériel est un état dégradé :

- `spot_only`
- `perp_only`
- `notional_mismatch`
- `unknown_fill_state`
- `unknown_order_state`

Hard rule :

```text
état dégradé => repair_or_unwind immédiat
état dégradé non résolu après cfg.max_leg_mismatch_duration_sec => STOPPING
```

Chaque transition doit être loguée avec ReasonCode stable.

#### 3.11.7 Hedge drift

Définition :

```text
hedge_ratio_notional = abs(perp_notional_usd) / spot_notional_usd
hedge_drift_notional = abs(spot_notional_usd - abs(perp_notional_usd)) / target_notional_usd
# Proposition à valider avant Phase 2, pour contrats linéaires uniquement :
hedge_ratio_base_units = abs(perp_delta_base) / spot_base_units
residual_delta_base = spot_base_units + signed_perp_delta_base
residual_delta_usd = residual_delta_base * spot_reference_price_usd
hedge_drift_pct = abs(residual_delta_base) / target_base_units
```

Règles :

```text
hedge_drift_pct <= cfg.max_hedge_drift_warn_pct
=> position saine

hedge_drift_pct > cfg.max_hedge_drift_warn_pct
=> rebalance/reduce selon cfg

hedge_drift_pct > cfg.max_hedge_drift_hard_pct
=> CLOSE ou repair immédiat
```

#### 3.11.8 Exit rules v1

Priorité des exits :

1. kill switch / drawdown / état critique ;
2. margin ou liquidation distance insuffisante ;
3. leg mismatch ou état order/fill inconnu trop longtemps ;
4. data hard fail ;
5. funding négatif hard ;
6. funding négatif persistant ;
7. edge net devenu négatif ;
8. basis drift extrême ;
9. `MARKET_NO_TRADE` sévère ;
10. timeout / anti-zombie ;
11. risk_off manuel selon policy.

Les exits de sécurité ignorent le min-hold économique. Les exits économiques respectent le min-hold sauf edge net négatif persistant ou funding négatif hard.

#### 3.11.9 Validation v1

Une configuration v1 ne peut pas devenir candidate prod sans :

- backtests multi-années et multi-actifs ;
- walk-forward ;
- split temporel out-of-sample ;
- stress fees/slippage/funding/missing data ;
- Monte Carlo par trades et par blocs temporels ;
- pass/fail automatique ;
- paper-live 48h sans crash, sans doublon, sans incohérence state.

Un backtest flatteur seul ne valide jamais la stratégie.

  

---

  

## 4) Terminologie figée

  

### 4.1 MarketMode

  

- MARKET_OK

- MARKET_DEFENSIVE

- MARKET_NO_TRADE

  

### 4.2 BotState

  

- INIT

- PRECHECK

- RUNNING

- RISK_OFF

- STOPPING

- STOPPED

  

### 4.3 Action

  

- OPEN

- CLOSE

- HOLD

- ROTATE (optionnel)

- SKIP

  

### 4.4 TradePermission (dans RiskContext)

  

- allow_open: bool

- allow_rotate: bool

- allow_close: bool

- allow_increase: bool


## **5) Échelles temporelles & séparation des analyses**

> Le bot opère sur un flux de ticks unique.  
> Les notions de macro / méso / stratégie / micro sont **des découpages d’analyse et de validation**, jamais des logiques de décision runtime.

---

## 5.1 Échelle macro — Années / cycles de marché

**But**  
Valider la **survie long terme**, la stabilité inter-années et éviter l’overfitting.

**Temporalité de référence**

- Années complètes : `2019 → 2025`
    
- Découpages possibles (offline uniquement) :
    
    - par année
        
    - par semestre
        
    - par grands cycles de marché
        

**Utilisation**

- Phase 5 (validation globale)
    
- Reporting long terme / investisseur
    
- Monte Carlo (stabilité inter-années)
    

**Séparation des artefacts**

`runs/   phase5/     validation_2019_2025/       per_year_results.parquet       summary.json       mc_results.parquet`

⚠️ **Règle** : le bot ne connaît pas les années.  
Il ne voit que des ticks. La séparation est **externe**.

---

## 5.2 Échelle méso — Régimes de marché / périodes caractéristiques

**But**  
Tester la robustesse **hors moyenne**, sur des périodes difficiles ou atypiques.

### Régimes déterministes (cfg-only, offline)

Basés sur la volatilité longue :

- LOW_VOL
    
- MID_VOL
    
- HIGH_VOL
    

Exemple de définition figée :

- vol_long_percentile < 25 → LOW_VOL
    
- 25–75 → MID_VOL
    
- > 75 → HIGH_VOL
    

### Périodes archétypes (calibration locale)

Exemples recommandés :

- Calme : 2019-04 → 2019-06
    
- Crash : 2020-02 → 2020-04
    
- Expansion : 2021-01 → 2021-05
    

**Utilisation**

- Phase 4 (calibration locale)
    
- Élimination des configs fragiles
    

**Séparation des artefacts**

`runs/   phase4/     calm_2019Q2/     crash_2020Q1Q2/     bull_2021H1/`

---

## 5.3 Échelle stratégie — Holding & funding economics

### 5.3.1 Cycle de funding (structurel)

**Temporalités effectives et versionnées par contrat**

Exemples : 1 h, 2 h, 4 h, 8 h ; liste non exhaustive. Les échéances peuvent changer. Le calendrier n'est pas optimisable, il est lu uniquement depuis `FundingSchedule` avec preuve point-in-time.

**Utilisation**

- Calcul du funding
    
- `funding_time_at_extreme`
    
- Déclencheurs d’exit liés au carry
    

---

### 5.3.2 Holding minimal économique (non temporel)

**Principe**

> Une position ne peut être sortie volontairement tant qu’elle n’a pas absorbé ses coûts.

**Critères (cfg-only)**

- `min_funding_events >= N`
    
- `cum_funding_pnl >= roundtrip_costs * k`
    
- `breakeven_reached == True`
    

👉 Le temps est **secondaire**.  
👉 Le critère est **économique**, pas chronologique.

**Utilisation**

- Phase 3 (allocator / exits)
    
- Anti-churn
    
- Anti-fees bleed
    

---

## 5.4 Échelle micro — Tick / décision

**Définition**

- Tick = unité atomique de décision
    
- Typiquement :
    
    - 1 minute (recommandé)
        
    - 5 minutes (datasets lourds)
        

**À chaque tick**

- mise à jour du cache
    
- calcul des features
    
- calcul des scores
    
- évaluation marché
    
- évaluation risque
    
- décision
    
- log
  
  ## **5 bis) Séparation par type de données (fondamental)**

> On ne sépare pas seulement par temps, mais par **nature des données**.

---

### 5bis.1 Données brutes (immutables)

`data/raw/<venue>/<product_type>/<instrument_id>/<date>.parquet`

- jamais modifiées
    
- reproductibilité totale
    
- utilisées pour Phase 4/5
    

---

### 5bis.2 Données dérivées (optionnelles)

`data/   processed/     features_cache/`

- EWMA / percentiles précomputés (optionnel)
    
- jamais obligatoires
    
- optimisation performance uniquement
    

---

### 5bis.3 Artefacts de run (résultats)

`runs/   phase4/     run_2024-09-12_15-30/       manifest.json       results.parquet       configs.parquet`

➡️ **La recherche vit ici, jamais dans le code.**

---

### 5bis.4 Logs d’audit (replay)

`runs/   phase5/     run_xxx/       logs/         cycles.jsonl.gz`

- audit
    
- debug
    
- preuve client / conformité

# 6) Schémas (domain)

  

Règles générales :

- Tout est sérialisable JSON (dataclasses).

- `ts` = int UTC ms partout.

- Champs optionnels = `Optional[...]` (None si indisponible).

- Pas de dumps complets dans Decision (snapshots minimaux).

  

### 6.1 Enums (domain/enums.py)

  

- RunnerMode: BACKTEST | LIVE

- ExecutionMode: PAPER | LIVE

- RunMode: NORMAL | DRY_RUN

- BotState: INIT | PRECHECK | RUNNING | RISK_OFF | STOPPING | STOPPED

- MarketMode: MARKET_OK | MARKET_DEFENSIVE | MARKET_NO_TRADE

- Action: OPEN | CLOSE | HOLD | ROTATE | SKIP

  

#### ReasonCode (liste stable)

Objectif : codes stables, catégorisés, pas de texte libre.

  

Kill / arrêt

  

- KILL_LICENSE_INVALID

- KILL_DRAWDOWN_LIMIT

- KILL_DATA_INTEGRITY

- KILL_MARGIN_RATIO_LOW (si margin guard activé)

  

Data / intégrité

  

- DATA_GAP_DETECTED

- DATA_LATE_FUNDING

- DATA_TIMESTAMP_MISMATCH

- DATA_CAPABILITY_MISSING

  

Microstructure

  

- NO_TRADE_SPREAD_TOO_WIDE

- NO_TRADE_VOLUME_TOO_LOW

- NO_TRADE_SLIPPAGE_TOO_HIGH

  

Marché / safety

  

- NO_TRADE_RULE_OF_GOLD

- MARKET_MODE_DEFENSIVE

- MARKET_MODE_NO_TRADE

  

Risk / garde-fous

  

- COOLDOWN_ACTIVE

- CAP_EXPOSURE_REACHED

- CAP_LEVERAGE_REACHED

- CAP_POSITIONS_REACHED

- PERMISSION_OPEN_DISABLED

- PERMISSION_ROTATE_DISABLED

  

Opportunity / allocation

  

- OPPORTUNITY_SIGNAL_VALID

- OPPORTUNITY_SIGNAL_INVALID

- ALLOCATOR_REBALANCE

- ALLOCATOR_MIN_HOLD_BLOCK

- ALLOCATOR_ROTATION_THRESHOLD_NOT_MET

- ALLOCATOR_BREAK_EVEN_NOT_REACHED

- ALLOCATOR_MIN_CYCLES_NOT_REACHED

  

Exits

  

- EXIT_TIMEOUT

- EXIT_NORMALIZATION

- EXIT_MARKET_RISK

  

Execution / ops

  

- EXEC_RETRY

- EXEC_IDEMPOTENT_DUPLICATE

- EXEC_PARTIAL_FILL

- OPS_BNB_REPLENISH

- OPS_BNB_REPLENISH_SKIPPED

  

Operator / control

  

- OPERATOR_RISK_OFF

- OPERATOR_STOP

- OPERATOR_RESUME

- OPERATOR_PAUSE_ENTRIES

  

Telegram

  

- TELEGRAM_COMMAND_RECEIVED

- TELEGRAM_UNAUTHORIZED

  

### 6.2 Modèles (domain/models.py)

  

MarketTick

  

- ts: int

- symbol: str

- venue: str (identifiant de venue stable, distinct de product_type et account_id)
- instrument_id: InstrumentKey (venue + product_type + venue_symbol + contract_version)
- event_ts, received_ts, available_ts, metadata_version, quote_currency, settle_currency

- mark_price: Optional[float]

- spot_price: Optional[float]

- bid: Optional[float]

- ask: Optional[float]

- volume_spot: Optional[float]

- open_interest: Optional[float]

- funding_rate: Optional[float] (taux réalisé au règlement uniquement, compatibilité)
- funding_observation: Optional[FundingRateObservation] (taux indicatif connu à available_ts, distinct du règlement)

- meta: dict (source, is_funding_event, schedule_id, data_quality)

  

FundingSchedule

  

- interval_seconds: int | None (valeur venue, pas de liste fixe ; historique versionné)
- next_event_ts_utc_ms, effective_from, source, version ; timestamps explicites si schedule irrégulier

- event_hours_utc: list[int] (optionnel, seulement si calendrier fixe documenté)

- timezone: "UTC" (figé)

  

### Features (subset minimal Phase 0 puis enrichi)

  

Funding

  

- funding_raw

- funding_delta

- funding_z_ewma

- funding_percentile

- funding_time_at_extreme_sec

- funding_events_since_open: Optional[int] (Phase 3+)

  

Structure

  

- realized_vol_short

- realized_vol_long

- realized_vol_short_percentile (crash regime)

- range_compression

- wickiness

- dist_vwap

  

Microstructure

  

- spread

- spread_percentile

- volume_percentile

- slippage_proxy

  

Basis / carry (Phase 3+ si spot dispo)

  

- basis (perp_mark - spot_mid)/spot_mid

- basis_percentile

- basis_z_ewma

  

System

  

- equity

- pnl_net

- dd_daily

- dd_global

- exposure

- leverage

- cooldown_active

- margin_ratio (si broker live le fournit)

- crash_regime (bool)

  

BreakevenGate (Phase 3+, déterministe)

  

- est_roundtrip_cost_usd: Optional[float] (fees+slippage open+close estimés)

- est_close_now_pnl_net_usd: Optional[float] (pnl net si close maintenant)

- breakeven_reached: Optional[bool] (pnl >= cost*buffer)

- notes: dict (debug)

  

Scores

  

- compression_score (0..1)

- decorrelation_score (0..1)

- microstructure_score (0..1) (optionnel)

- flags: dict

  

MarketAssessment

  

- market_mode: MarketMode

- reasons: list[ReasonCode]

- notes: dict

  

Decision

  

- ts: int

- action: Action

- symbol: str (peut être "*" si décision portfolio globale)

- market_mode: MarketMode

- target_exposure: float (0..1)

- reasons: list[ReasonCode]

- orders: list[OrderRequest]

- features_snapshot: dict

- scores_snapshot: dict

- notes: dict

- target_portfolio: Optional[dict[str,float]] (Phase 3+ multi-paires)

  

Execution models (Phase 2+)

  

OrderRequest

  

- client_order_id: str

- symbol: str

- side: str (BUY/SELL)

- venue: str (SPOT/FUTURES)

- order_type: str (MARKET/LIMIT)

- time_in_force: Optional[str]

- qty: float

- price: Optional[float]

- reduce_only: bool

- tag: str (STRATEGY | EXIT | OPS_FEE_ASSET | RECOVERY ; OPS_BNB alias historique du profil Binance)

- meta: dict

  

OrderAck

  

- client_order_id

- exchange_order_id

- status

- ts

- meta

  
  
  

Fill

- client_order_id: str

- exchange_order_id: Optional[str]

- filled_qty: float

- avg_price: float

- fees_paid: float

- fees_asset: Optional[str]

- ts: int

- meta: dict

  

Position

- symbol: str

- spot_qty: float

- futures_qty: float

- avg_entry_price_spot: Optional[float]

- avg_entry_price_futures: Optional[float]

- notional: Optional[float]

- opened_ts: Optional[int]

- last_update_ts: Optional[int]

- meta: dict

  

PortfolioState

- equity: float

- cash: float

- positions: dict[str, Position]

- open_orders: dict[str, OrderAck]

- dd_daily: float

- dd_global: float

- last_ts: int

- meta: dict

---

  

---

  

## 7) Contrats (interfaces minimales)

  

### 7.1 CLI (funding_bot_cli.py)

  

Args minimales :

  

- --mode {backtest|live}

- --preset {backtest|paper|live}

- --config path.yaml

- --dry-run

- --command {none|risk_off|stop|pause_entries|resume}

- --dataset path (backtest, optionnel si builder)

- --start YYYY-MM-DD --end YYYY-MM-DD (backtest, si applicable)

  

Responsabilités :

  

- charge config via loader + validate

- applique command (control_flags)

- instancie runner + run()

  

### 7.2 DataSource (data/adapters/interface.py)

  

- ping() -> None

- capabilities() -> dict (has_oi, has_bid_ask, has_spot, has_margin, etc.)

- get_funding_schedule(instrument_key) -> FundingSchedule (version point-in-time)

- stream(clock) -> Iterator[MarketTick]

  

### 7.3 Broker (execution/broker_interface.py)

  

- ping() -> None

- place_orders(list[OrderRequest]) -> list[OrderAck]

- cancel_order(client_order_id)

- sync_positions() -> dict[InstrumentKey, Position]

- get_balances() -> dict[str, float]

- get_margin_ratio() -> Optional[float] (si dispo ; live bloqué si état de marge requis non vérifié)

- set_fees_pay_asset(asset: str) (optionnel)

  

### 7.4 Ledger (execution/ledger.py)

  

- seen(client_order_id) -> bool

- record_intent(req)

- record_ack(ack)

- record_fill(fill)

- load_open_orders() -> list[OrderAck]

- recover(broker) -> None

- record_control_event(command, ts, source)

  

Stockage : SQLite, tables :

  

- order_intents, order_acks, fills

- control_flags, run_meta

  

### 7.5 Market filter (strategy/market_filter.py)

  

Signature figée :

  

- evaluate_market(feats: Features, scores: Scores, cfg: BotConfig) -> MarketAssessment

  

Règle d’or prioritaire (C0) : hard return, reason unique.

  

### 7.6 Risk engine (risk/risk_engine.py)

  

- evaluate(tick, feats, scores, assessment, portfolio, cfg) -> RiskContext

  

RiskContext contient :

  

- permission: TradePermission

- cooldown_active

- dd_breached

- license_invalid

- data_integrity_failed

- crash_regime

- margin_ratio_low

- reasons: list[ReasonCode]

  

### 7.7 Decision engine (strategy/decision_engine.py)

  

- decide(tick, feats, scores, assessment, risk_ctx, portfolio, cfg) -> Decision

  

Principes :

  

- hard gates > market gates > permission gates > allocator/opportunity > orders

- Phase 1 : HOLD/SKIP uniquement

- Phase 3 : produit target_portfolio + orders via diff

  

### 7.8 Allocator multi-paires (Phase 3+)

  

Nouveau : strategy/allocator.py

  

- propose_target_portfolio(universe_state, portfolio, cfg) -> TargetPortfolio

  

Doit respecter :

  

- max_symbols_held

- rebalance_interval_min

- rotation_threshold

- cooldown_after_rotation_min

- min-hold économique (Break-even gate + min cycles)

  

### 7.9 Runner pipeline (runners/base_runner.py)

  

Ordre strict, figé :

  

1. state_machine.step(ts)

2. integrity.validate(tick)

3. cache.update(tick) (append-only)

4. feats = features.compute(tick, cache, portfolio, cfg)

5. scores = scores.compute(feats, cache, cfg)

6. assessment = market_filter.evaluate_market(feats, scores, cfg)

7. risk_ctx = risk_engine.evaluate(tick, feats, scores, assessment, portfolio, cfg)

8. decision = decision_engine.decide(...)

9. ops_pre = fee_asset_manager.maybe_replenish(...) (si enabled, capability confirmée et permission OK)

10. execution.apply(decision + ops_pre) via broker+ledger (si !dry-run)

11. portfolio.apply(exec_result)

12. logger.log_cycle(...)

13. metrics.update(...)

  

---

  

## 8) Funding schedules & config schema (règles + paramétrage)

  

### 8.1 Funding schedules (venue-specific, versionnés) — règle exacte

  

#### 8.1.1 FundingScheduleMode (config)

  

- `funding_schedule_mode`: `"fixed"` | `"per_symbol"`

  

**Si `fixed` :**

  

- `funding_interval_hours`: durée positive documentée (1/2/4/8 h illustratifs, pas une liste fermée) ; préférer interval_seconds

- `funding_event_hours_utc`: `list[int]` **dérivée automatiquement** de `funding_interval_hours` et validée (triée, unique)

  

**Si `per_symbol` :**

  

- `funding_schedule_by_symbol`: `dict[InstrumentKey, FundingSchedule]` (nom historique ; clé venue/instrument/version)

- `funding_event_hours_utc` est alors **défini par symbole** (via `FundingSchedule.event_hours_utc`)

  

#### 8.1.2 Détection funding event

  

- `is_funding_event(ts_utc, schedule) -> bool`

- `tick.funding_rate` **non-null uniquement si** `is_funding_event == True`

- logs contiennent `meta.is_funding_event`

  

---

  

### 8.2 Config schema (`config/schema.py`)

  

#### Principes

  

- Typage strict + ranges.

- Hard limits (survie) **distincts** des soft limits (calibrables).

- Toutes les fenêtres exprimées en **nombre de points** (pas en durée ambiguë).

- **Aucun défaut caché** : si une valeur requise manque, `validate_config` échoue.

  

#### 8.2.1 Champs de config (minimum)

  

**Runtime**

  

- `runner_mode`: `RunnerMode`

- `execution_mode`: `ExecutionMode`

- `run_mode`: `RunMode`

- `symbols_universe`: `list[InstrumentPairKey]` (chaque paire contient venue + spot + perp + version)

- `cycle_interval_sec`: `int` (live uniquement, `>= 1`)

  

**Funding schedule (runtime)**

  

- `funding_schedule_mode`: `"fixed"` | `"per_symbol"`

- si `funding_schedule_mode == "fixed"` :

- `funding_interval_hours`: durée positive documentée (1/2/4/8 h illustratifs, pas une liste fermée) ; préférer interval_seconds

- `funding_event_hours_utc`: `list[int]` **dérivée/validée** (pas de valeur “globale” imposée)

- si `funding_schedule_mode == "per_symbol"` :

- `funding_schedule_by_symbol`: `dict[InstrumentKey, FundingSchedule]` (nom historique ; clé venue/instrument/version) (obligatoire)

- si `FundingSchedule.event_hours_utc` est applicable, il doit être trié + unique ; sinon échéances UTC explicites versionnées. Le mode fixed n'est admis que pour un profil ou un sous-univers à calendrier fixe documenté, jamais comme valeur globale.

  

**Windows (soft)**

  

- `win_funding_ewma`

- `win_funding_percentile`

- `win_corr`

- `win_vol_short`

- `win_vol_long`

  

**Thresholds (soft, relatifs)**

  

- `funding_extreme_mode`: `"z"` | `"percentile"` | `"either"` (fige A/B/C)

- `z_funding_extreme`

- `p_funding_extreme`

- `compression_high`

- `decorrelation_high`

- `spread_max_percentile`

- `volume_min_percentile`

**Strategy Contract v1**

- `strategy.version`: `"cash_carry_spot_perp_v1"`
- `strategy.exchange_scope`: `"same_venue_multi_adapter"`
- `strategy.spot_connector`: `"<configured_spot_adapter>"`
- `strategy.perp_connector`: `"<configured_linear_perp_adapter>"`
- `strategy.allowed_construction`: `"long_spot_short_perp"`
- `strategy.hedge_ratio_target`: `1.0` (convention explicite à valider : base units pour linéaires)
- `strategy.hedge_metric`: `base_units` (proposé ; migration des seuils obligatoire)
- `strategy.expected_holding_events`: null (à calibrer)
- `venues`: liste explicite de profils ; aucune venue live par défaut
- `strategy.max_hedge_drift_warn_pct`
- `strategy.max_hedge_drift_hard_pct`

**Funding economics v1**

- `funding.require_positive_expected_funding`: `true`
- `funding.funding_haircut`
- `funding.min_expected_net_edge_usd`
- `funding.min_expected_net_edge_bps`
- `funding.funding_negative_hard_threshold`
- `funding.max_negative_funding_cycles`
- `funding.max_negative_edge_cycles`
- `funding.funding_event_no_trade_before_sec`
- `funding.funding_event_no_trade_after_sec`
- `funding.min_entry_lead_time_before_funding_sec`

  

**Risk hard limits**

  

- `dd_max_daily`

- `dd_max_global`

- `max_leverage`

- `max_exposure`

- `max_positions`

- `min_liquidation_distance_pct`

- `max_symbol_notional_usd`

- `max_total_notional_usd`

- `max_symbol_equity_pct`

- `max_total_equity_pct`

  

**Execution**

  

- `fees_model` (maker / taker)

- `slippage_model` (fixe / proportionnel)

- `order_policy`: `"limit_ioc_with_slippage_cap"` en v1

- `open_sequence`: `["spot_buy", "perp_short"]`

- `close_sequence`: `["perp_close", "spot_sell"]`

- `max_leg_mismatch_duration_sec`

- `max_unknown_order_state_sec`

- `idempotence_bucket_sec`

- `retry_policy` (`max_attempts`, `backoff`, `jitter`)

**Universe v1**

- `universe.require_spot_and_perp`: `true`
- `universe.min_history_days`
- `universe.max_spread_bps`
- `universe.max_slippage_bps`
- `universe.min_volume_usd`
- `universe.allow_new_listings`: `false` en v1

---

  

# 9) Multi-paires, rotation et min-hold économique

### 9.1 Paramètres figés (config)

#### **Universe & rotation**

- `symbols_universe: list[InstrumentPairKey]`  
    Univers de paires autorisées (input explicite, pas d’auto-découverte implicite).
    
- `max_symbols_held: int`  
    Nombre maximum de paires détenues simultanément (K).
    
- `rebalance_interval_min: int`  
    Fréquence minimale entre deux décisions de réallocation globale.
    
- `rotation_threshold: float`  
    Différence minimale de score d’opportunité requise pour justifier une rotation.
    
- `cooldown_after_rotation_min: int`  
    Délai minimum après une rotation avant toute nouvelle réallocation.
    
- `max_turnover_per_day: Optional[float]`  
    Limite de turnover quotidienne (anti-sur-trading).
    

---

#### **Min-hold économique (obligatoire)**

Le bot **n’impose pas un temps minimum arbitraire** avant sortie.  
Il impose un **seuil de rentabilité minimale**, tenant compte :

- des frais d’ouverture,
    
- des frais de fermeture,
    
- du slippage estimé,
    
- du nombre de cycles de funding déjà encaissés.
    

Paramètres :

- `min_hold_mode: "profitability" | "time" | "both"`  
    Défaut : `"profitability"`.
    
- `min_hold_cycles: int`  
    Nombre minimal de **cycles de funding** à encaisser avant toute sortie volontaire  
    (ex : 1–2 cycles, selon l’intervalle de funding).
    
- `min_hold_break_even: "strict" | "expected"`  
    Défaut : `"strict"`.
    
- `min_hold_fee_buffer_mult: float`  
    Multiplicateur de sécurité sur le coût total du round-trip  
    (ex : 1.25 → marge de sécurité de 25 %).
    
- `exit_allow_loss: bool`  
    Défaut : `False`.  
    Si `False`, toute sortie volontaire en perte est interdite  
    (hors risk_off / stop / crash / margin guard).
    
- `max_hold_minutes: Optional[int]`  
    Garde-fou anti-position zombie  
    (utilisé uniquement si `min_hold_mode = "time"` ou `"both"`).
    

---

### **9.2 Règles de fonctionnement**

- Le bot sélectionne **top-K paires** selon le score d’opportunité net de pénalités.
    
- La réallocation n’est autorisée que :
    
    - à `rebalance_interval_min`, **ou**
        
    - si `delta_score >= rotation_threshold`.
        
- Toute rotation respecte `cooldown_after_rotation_min`.
    
- Aucune sortie ou rotation volontaire n’est autorisée **avant validation du min-hold économique**, sauf exceptions critiques.
    

---

### **9.3 Min-hold économique — définition formelle**

Une **sortie ou rotation volontaire** est autorisée **uniquement si toutes les conditions suivantes sont remplies** :

1. **Funding minimal encaissé**
    
    `funding_events_since_open >= min_hold_cycles`
    
2. **Rentabilité nette suffisante**
    
    En mode `"strict"` :
    
    `est_close_now_pnl_net_usd >= est_roundtrip_cost_usd * min_hold_fee_buffer_mult`
    
    Où :
    
    - `est_roundtrip_cost_usd` inclut :
        
        - frais d’ouverture,
            
        - frais de fermeture,
            
        - slippage estimé,
            
        - éventuels coûts de financement négatifs.
            
3. **Aucune sortie en perte volontaire**
    
    - Si `exit_allow_loss = False`, une sortie avec PnL net négatif est bloquée,  
        sauf si déclenchée par :
        
        - `STOPPING`,
            
        - `RISK_OFF`,
            
        - crash regime,
            
        - margin / liquidation guard.
            

---

### **9.4 Mode “expected” (optionnel, cfg-only)**

Si `min_hold_break_even = "expected"` :

- Une sortie est autorisée même sans break-even strict **uniquement si** :
    
    - l’espérance de gain net sur les prochains cycles de funding  
        est **inférieure au coût d’opportunité** (défini explicitement dans la config),
        
- Cette logique :
    
    - reste **cfg-only**,
        
    - est **testée indépendamment**,
        
    - ne peut jamais s’activer implicitement.
        

---

### **9.5 Principes non négociables**

- Le min-hold est **économique**, pas temporel.
    
- Le bot ne “panique” pas sur une position à peine ouverte.
    
- Aucune rotation chaotique ou fee-driven churn.
    
- Toute exception au min-hold est **explicitement tracée** via ReasonCodes.
  

---

  

## 10) Drift / crash / carry safety

  

### 10.1 Basis & margin guard (Phase 3/6)

  

Features :

  

- basis, basis_percentile, basis_z_ewma

- margin_ratio (si dispo)

- liquidation_distance_pct (si broker live le fournit ou si calculable)

- hedge_drift_pct (Strategy Contract v1)

  

Hard rules :

  

- margin_ratio < cfg.margin_ratio_min -> BotState STOPPING (close all best effort)

- liquidation_distance_pct < cfg.min_liquidation_distance_pct -> BotState STOPPING ou CLOSE selon cfg

- hedge_drift_pct > cfg.max_hedge_drift_hard_pct -> repair_or_unwind immédiat

- basis extrême contre la position -> RISK_OFF ou réduction/close selon cfg

  

Paramètres :

  

- margin_ratio_min

- min_liquidation_distance_pct

- max_hedge_drift_warn_pct / max_hedge_drift_hard_pct

- basis_extreme_percentile / basis_extreme_z

- basis_guard_action: "risk_off" | "reduce" | "stop"

  

### 10.2 Crash regime flag

  

Déclencheur déterministe (cfg-only) :

  

- realized_vol_short_percentile >= cfg.crash_vol_pctl

OU wickiness >= cfg.crash_wick_threshold

OU spread_percentile >= cfg.crash_spread_pctl

  

Effet :

  

- allow_open=False, allow_increase=False

- exits autorisés

- logs + reason EXIT_MARKET_RISK / PERMISSION_OPEN_DISABLED

  

---

  

## 11) Couper les positions / laisser finir sans ré-enchaîner

  

### 11.1 Commands opérateur (terminal)

  

- risk_off : pas d’entrées, closes autorisés

- stop : STOPPING + close-all + exit

- pause_entries : allow_open=False sans changer d’état (optionnel)

- resume : retour PRECHECK->RUNNING (si conditions ok)

  

Persistance :

  

- runs/control/control.json ou table sqlite control_flags

- chaque commande est loggée (ledger + logs JSONL)

  

### 11.2 Policy “laisser finir si pas rentable”

  

Config :

  

- risk_off_exit_policy: "exits_only" | "best_effort_close"

  

Règles :

  

- exits_only : fermeture uniquement quand exits se déclenchent, sans nouvelles entrées

- best_effort_close : close immédiat en RISK_OFF

  

---

  

## 12) Fee asset manager optionnel — exemple historique BNB (Binance uniquement)

  

### 12.1 Objectif

  

Maintenir une réserve de fee asset uniquement lorsque la venue, le compte et le produit supportent cette option et que le bénéfice net est prouvé. Désactivé par défaut ; le cas BNB ci-dessous ne s’applique qu’au profil Binance éligible. Ne pas acheter d’actif de frais sans capability et autorisation.

  

### 12.2 Paramètres

  

- fees.pay_with_bnb: bool

- fees.bnb_min_balance: float

- fees.bnb_target_balance: float

- fees.bnb_replenish_cooldown_min: int

- fees.bnb_buy_max_quote: float (cap USDT)

- fees.bnb_venue: SPOT (défaut)

  

### 12.3 Règles

  

- Ne pas acheter BNB en STOPPING.

- En RISK_OFF : par défaut pas d’achat (simplicité), configurable.

- Tout achat BNB = OrderRequest tag=OPS_BNB, reason OPS_BNB_REPLENISH.

- Idempotence via client_order_id dédié.

  

---

  

## 13) Datasets, backtest, reproductibilité

Cette section définit **comment les données sont construites, séparées, utilisées et rejouées**.  
Elle est la **source de vérité** pour toute simulation, calibration, validation et audit.

---

### 13.1 Sources acceptées

Le backtest doit accepter **exclusivement** :

- **Datasets locaux** : CSV ou **Parquet (recommandé)**
    
- **Dataset builder via API** : outil offline qui télécharge, normalise et stocke les données en Parquet
    

**Règle absolue**  
La calibration et la validation doivent être **reproductibles** :  
→ les backtests **ne s’exécutent jamais directement sur une API live**, uniquement sur des fichiers figés (Parquet).

---

### 13.2 Format dataset minimal par symbole

Chaque dataset par symbole doit contenir au minimum :

**Champs obligatoires**

- `ts` (UTC ms)
    
- `mark_price` (ou `close`)
    
- `spot_price` (si cash & carry / basis)
    
- `funding_rate` **uniquement aux funding events** (sinon `NULL`)
    

**Champs optionnels (si disponibles)**

- `volume_spot`
    
- `bid`, `ask`
    
- `open_interest`
    

---

### 13.3 Gestion multi-paires

Le backtest runner doit supporter **N symboles simultanément** :

- soit via un **stream global trié par `ts`** (recommandé),
    
- soit via des streams par symbole fusionnés de manière déterministe.
    

Règle : l’ordre temporel global est **strict** (no lookahead inter-symboles).

---

### 13.4 Backtest : no lookahead + funding events (règle pratique)

- Granularité de tick recommandée : **1 minute**  
    (5 minutes autorisées si contraintes dataset)
    
- `funding_rate` est présent **uniquement** aux timestamps correspondant au `FundingSchedule`
    
- Le dataset builder doit positionner :
    
    - `meta.is_funding_event = True` lorsque `funding_rate` est non-null
        

---

## 13.5 Temporalités de travail (séparation stricte)

Le bot manipule **plusieurs échelles temporelles**, chacune avec un rôle précis.  
**Aucune ne doit être mélangée implicitement.**

---

### 13.5.0 Vue d’ensemble — les 4 échelles de temps (macro → micro)

Le bot opère simultanément sur quatre horizons distincts :

1. **Macro — Années / cycles de marché**  
    Survie long terme, anti-overfitting.
    
2. **Méso — Régimes / périodes archétypes**  
    Robustesse hors moyenne (calme, crash, expansion).
    
3. **Stratégie — Économie du carry**  
    Funding, coûts, min-hold économique, exits rationnels.
    
4. **Micro — Tick / décision**  
    Déterminisme, no lookahead, replay exact.
    

Ces échelles sont **contractuelles** et utilisées à des phases différentes (Phase 3 → Phase 5).

---

### 13.5.1 Tick (granularité fondamentale)

**Définition**

- Le _tick_ est l’unité atomique de décision.
    
- Par défaut : **1 minute**.
    
- Optionnel : 5 minutes si dataset lourd.
    

**Rôle**

- Synchronise tout le pipeline :
    
    - data → features → scores → market/risk → decision → execution → logs
        
- Garantit :
    
    - déterminisme,
        
    - no lookahead,
        
    - replay exact.
        

**Règle**

- Toute décision est prise **à un tick donné (`ts`)**.
    
- Même un `HOLD` génère un tick loggué.
    

---

### 13.5.2 Funding events (temporalité discrète, non continue)

**Définition**

- Événements discrets dépendants du contrat :
    
    - Échéances versionnées par venue/instrument, par exemple 1 h / 2 h / 4 h / 8 h, sans intervalle imposé.
        
- Ce ne sont **pas des bougies**.
    

**Règles**

- `tick.funding_rate` est `NULL` hors événements de règlement ; les observations indicatives distinctes peuvent être disponibles entre deux règlements.
    
- Il devient non-null uniquement pour un événement de règlement effectivement disponible ; conserver effective_ts et available_ts distincts.
    
- Le bot :
    
    - connaît le schedule,
        
    - ne devine jamais un funding intermédiaire.
        

**Usage**

- Calcul du carry réel.
    
- Comptage des cycles (`funding_events_since_open`).
    
- Min-hold économique (voir §8).
    

---

### 13.5.3 Fenêtres statistiques (rolling / EWMA)

**Définition**

- Fenêtres exprimées **en nombre de ticks**, jamais en durée implicite.
    

**Exemples**

- `win_funding_ewma = 240` (≈ 4h en 1m)
    
- `win_vol_short = 60`
    
- `win_vol_long = 720`
    

**Règle**

- Les fenêtres servent uniquement à la **normalisation** :
    
    - z-score,
        
    - percentiles,
        
    - corrélations.
        
- Elles **n’impliquent aucune décision directe**.
    

---

### 13.5.4 Min-hold économique (temporalité métier)

**Principe**  
Le bot ne raisonne pas en temps minimum, mais en **rentabilité nette minimale**.

Conditions **cumulatives** avant sortie ou rotation volontaire :

1. `funding_events_since_open >= min_hold_cycles`
    
2. `breakeven_reached == True`  
    (PnL net ≥ coûts round-trip × buffer)
    

👉 Le temps n’est qu’un **proxy secondaire**, jamais le critère principal.

---

### 13.5.5 Blocs temporels (Monte Carlo)

Unités autorisées pour Monte Carlo :

- **Trade** (open → close)
    
- **Bloc de jours** (ex : 5–7 jours)
    

Interdit :

- Monte Carlo tick-by-tick
    
- Simulation de prix synthétique
    

---

### 13.5.6 Macro — Années / cycles de marché

**Temporalité de référence**

- Années complètes :  
    `2019, 2020, 2021, 2022, 2023, 2024, 2025`
    

**Découpage autorisé**

- par année,
    
- par semestre,
    
- par grands cycles explicitement définis.
    

**Usage**

- Phase 5 : validation globale.
    
- Reporting long terme.
    
- Monte Carlo : stabilité inter-années.
    

---

### 13.5.7 Méso — Régimes / périodes archétypes

**Régimes standards (volatilité longue)**

- LOW_VOL : percentile < 25
    
- MID_VOL : 25–75
    
- HIGH_VOL : > 75
    

**Périodes archétypes (par défaut)**

- Calme : 2019-04 → 2019-06
    
- Crash : 2020-02 → 2020-04
    
- Expansion : 2021-01 → 2021-05
    

**Usage**

- Phase 4 : calibration locale.
    
- Filtrage des configs dangereuses.
    

---

## 13.6 Séparation par nature de données (fondamental)

La reproductibilité repose sur une séparation stricte par **nature**.

### A) Données brutes (immutables)

`data/raw/<venue>/<symbol>.parquet`

- jamais modifiées
    
- source de vérité
    

### B) Données dérivées (optionnelles)

`data/processed/<…>/`

- caches / accélération uniquement
    
- toujours régénérables depuis `raw`
    

### C) Artefacts de run

`runs/<phase>/<run_id>/`

- résultats, métriques, configs
    
- la recherche vit ici, pas dans le code
    

### D) Logs d’audit / replay

`runs/<phase>/<run_id>/logs/`

- JSONL compressé
    
- audit, debug, preuve client
    

---

### 13.6.1 Convention de dossiers `runs/` (contrat stable)

Exemple Phase 5 :

`runs/phase5/validation_2019_2025/<run_id>/   manifest.json   per_year_results.parquet   summary.json   monte_carlo/     mc_results.parquet     mc_summary.json     figures/   (optionnel)   logs/        (optionnel)`

---

## 13.7 Capital initial & simulations multi-capital

Le capital initial (`initial_equity`) est un **paramètre de run**, pas de stratégie.

- Il peut varier librement (1k → plusieurs millions).
    
- Les règles, seuils et décisions restent **identiques**.
    

**Comparabilité**  
Les résultats doivent être analysés via métriques normalisées :

- CAGR
    
- maxDD %
    
- turnover
    
- time-in-trade
    
- probabilité de ruine (si définie)
    

**Traçabilité**

- `initial_equity` est enregistré dans `manifest.json`.
    

**Règle Phase 5**  
Les simulations multi-capital sont **obligatoires** pour identifier :

- capital minimal viable,
    
- zones stables,
    
- zones de risque structurel.
---

  

##  14) Calibration, validation globale & Monte Carlo

Ce chapitre définit **comment la stratégie est évaluée, stress-testée et validée**  
avant toute utilisation live ou vente client.

Il ne décrit **ni les données brutes**, ni les règles de décision,  
mais **la méthodologie de preuve de robustesse**.

---

### 14.1 Phase 4 — Calibration locale (réduction de l’espace des paramètres)

**Objectif**

Réduire drastiquement l’espace des paramètres en éliminant :

- les configurations instables,
    
- les configs sensibles à un seul régime,
    
- les configs dépendantes d’un actif unique,
    
- les configs “PnL flatteur mais fragile”.
    

Cette phase **ne cherche pas la performance maximale**,  
mais la **sécurité structurelle**.

**Périmètre**

- Périodes contrastées (exemples) :
    
    - calme,
        
    - crash,
        
    - expansion,
        
    - range prolongé.
        
- Sous-ensemble représentatif d’actifs (Tier A/B).
    

**Outputs obligatoires**

- `results.parquet`  
    → 1 ligne par `(config_id, symbol, période)`
    
- `configs.parquet`  
    → mapping `config_id → paramètres`
    
- `manifest.json`  
    → `run_id`, git hash, seed, scope exact (années, symboles, granularité)
    
- Logs détaillés **uniquement** pour la shortlist retenue (optionnel)
    

**Règle dure**

Aucune config ne passe en Phase 5 si :

- elle dépend d’un seul régime,
    
- elle affiche un drawdown excessif sur une sous-période,
    
- elle viole les contraintes économiques (fees, min-hold, churn).
    

---

### 14.2 Phase 5 — Validation globale (2019–2025, multi-assets)

**Objectif**

Tenter de **casser** les meilleures configurations issues de la Phase 4  
sur l’historique long complet.

**Temporalité**

- Années complètes :  
    `2019 → 2025`
    
- Multi-assets simultanés.
    

**Critères de sélection**

La sélection finale est basée sur la **robustesse**, jamais sur le PnL pur :

- worst-case annual return,
    
- max drawdown,
    
- stabilité inter-années,
    
- régularité du carry,
    
- comportement en périodes de stress.
    

**Règle éliminatoire**

Toute configuration dont la performance dépend majoritairement :

- d’une seule année,
    
- d’un seul régime de volatilité,
    
- d’un seul actif,
    

est **rejetée**, même si son PnL global est supérieur.

---

### 14.3 Monte Carlo (Phase 5) — léger, reproductible, sans lookahead

**Objectif**

Estimer la **distribution des résultats** (PnL final, MaxDD, tail risk)  
sans rejouer le marché tick-by-tick.

Le Monte Carlo :

- **ne modifie jamais les décisions**,
    
- **ne simule jamais de prix**,
    
- rééchantillonne uniquement des **unités de performance réelles**  
    issues des backtests figés (Parquet).
    

**Unités autorisées**

Deux modes exclusifs et configurables :

1. **TRADES**
    
    - bootstrap sur la liste des trades (open → close)
        
2. **BLOCS**
    
    - bootstrap sur des blocs temporels fixes (ex : 7 jours)
        

**Interdit**

- Monte Carlo tick-by-tick
    
- Génération de prix synthétiques
    
- Réécriture des règles de décision
    

**Mesures produites**

- distribution PnL final,
    
- distribution MaxDD,
    
- percentiles (p50 / p10 / p5 / p1),
    
- probabilité de dépassement des seuils de drawdown.
    

---

### 14.4 Capital initial & simulations multi-capital (axe de validation)

Le capital initial (`initial_equity`) est un **paramètre de run**,  
jamais un paramètre de stratégie.

Il peut varier librement entre les runs  
(ex : 1k, 10k, 100k, 1M+),  
sans modifier :

- les règles,
    
- les seuils,
    
- les décisions,
    
- les ReasonCodes.
    

La stratégie doit réagir **mécaniquement** aux contraintes économiques induites :

- frais,
    
- sizing,
    
- min-hold économique,
    
- drawdown,
    
- rotation et churn,
    

sans aucune logique conditionnelle spécifique au capital.

**Comparabilité obligatoire**

Les résultats doivent être comparables entre capitaux via des métriques normalisées :

- CAGR,
    
- maxDD %,
    
- turnover,
    
- time-in-trade,
    
- probability of ruin.
    

**Règle**

Les simulations multi-capital sont **obligatoires en Phase 5**  
afin d’identifier :

- le capital minimal viable,
    
- les zones de rendement stable,
    
- les zones de risque structurel.
    

---

### 14.5 Sorties finales Phase 5

À l’issue de la Phase 5, le système produit :

- une **shortlist de configurations robustes**,
    
- un preset **`prod_safe`**,
    
- un preset **fallback conservateur**,
    
- un manifest complet justifiant chaque choix.
    

Ces presets sont les **seuls autorisés** pour :

- paper-live,
    
- live,
    
- distribution client.

## 14.6 Sélection finale (intersection des tests) — PASS/FAIL automatique

### Objectif

La sélection finale **ne se fait pas à la main** et **pas** sur du PnL brut.  
Une configuration est **éligible** uniquement si elle passe **tous** les axes de validation Phase 5 :

- **Macro** (années 2019–2025) : robustesse inter-années
    
- **Méso** (régimes / périodes archétypes) : robustesse hors moyenne
    
- **Monte Carlo TRADES** : tail risk via bootstrap trades
    
- **Monte Carlo BLOCS** : tail risk via bootstrap blocs temporels
    
- **Multi-capital** : stabilité vs taille de portefeuille
    

**Règle contractuelle :**

`FINALISTS = intersection(PASS_macro, PASS_meso, PASS_mc_trades, PASS_mc_blocks, PASS_multi_capital)`

Aucune config ne peut être validée si elle échoue sur un axe, même si elle est meilleure “en moyenne”.

---

### 14.6.1 Identité de configuration (contrat `config_id`)

Chaque configuration doit être identifiée par un `config_id` **stable** et propagé partout :

- `results.parquet`
    
- `per_year_per_asset.parquet`
    
- `mc_results.parquet` / `mc_summary.parquet`
    
- `manifest.json`
    

**Règle :** toute agrégation, sélection ou comparaison est **invalide** si `config_id` est manquant.

---

### 14.6.2 Gates (seuils) — cfg-only, versionnés

Les règles PASS/FAIL sont **cfg-only** (jamais codées en dur) et versionnées via preset.  
Les seuils sont copiés tels quels dans un artefact `gates.json` (traçabilité).

Exemples de clés (noms stables) :

**Gates Macro**

- `selection.max_dd_global_pct`
    
- `selection.worst_year_return_min`
    
- `selection.max_year_concentration_pct` (optionnel)
    

**Gates Méso**

- `selection.max_dd_high_vol_pct`
    
- `selection.worst_regime_return_min`
    
- `selection.max_regime_dependence_pct` (optionnel)
    

**Gates Monte Carlo (TRADES)**

- `selection.mc_trades_p5_pnl_min`
    
- `selection.mc_trades_prob_loss_max`
    
- `selection.mc_trades_prob_dd_breach_max`
    

**Gates Monte Carlo (BLOCS)**

- `selection.mc_blocks_p5_pnl_min`
    
- `selection.mc_blocks_prob_dd_breach_max`
    

**Gates Multi-capital**

- `selection.capital_grid: list[float]`  
    (ex: `[1000, 3500, 14000, 30000, 65000, 123000, 500000, 2305040]`)
    
- `selection.min_capital_viable` (optionnel)
    
- `selection.capital_stability_rule`  
    (ex: “doit passer tous les gates sur tous les capitaux” ou “sur au moins N capitaux”)
    

**Règle :** les gates utilisés pendant la run doivent être persistés dans `gates.json`.

---

### 14.6.3 Artefacts de sélection (sorties obligatoires)

À la fin de la Phase 5, la sélection produit automatiquement :

`runs/phase5/<run_id>/selection/`

Contenu obligatoire :

1. **`gates.json`**
    

- snapshot des seuils (issus du cfg/preset)
    
- références : `run_id`, `git_hash`, `seed_base`, etc.
    

2. **`pass_fail.parquet` (contrat)**  
    1 ligne par `config_id` :
    

- `config_id: str`
    
- `pass: bool`
    
- `failed_axes: list[str]` (ex: `["MACRO", "MC_TRADES"]`)
    
- `failed_rules: list[str]` (ex: `["max_dd_global_pct", "mc_trades_prob_dd_breach_max"]`)
    
- `notes: dict` (optionnel)
    

3. **`finalists.parquet`**
    

- subset des configs `pass=True`
    
- triées par score robuste (cf §14.6.4)
    

4. **`rejections.parquet`** (optionnel mais recommandé)
    

- détails d’échec (par année / régime / capital) pour debug
    

5. **Exports presets (obligatoires)**
    

- `prod_safe.yaml` (preset final)
    
- `fallback.yaml` (preset conservateur)
    

**Règle dure :** si `pass_fail.parquet` ou `gates.json` manquent, la run Phase 5 est **invalide**.

---

### 14.6.4 Classement robuste (après PASS/FAIL)

Le classement ne s’applique **qu’aux finalistes** (pass=True).  
On classe via un score robuste **cfg-only**, priorisant la survie :

Priorités :

1. survie / worst-case / maxDD
    
2. stabilité inter-années (variance)
    
3. rendement (CAGR / PnL net)
    

Exemple indicatif (cfg-only) :

- `robust_score = median_annual_return - α * worst_maxDD - β * variance_yearly`
    

Le scoring ne doit jamais “sauver” une config rejetée par un gate.

---

### 14.6.5 Figures (optionnelles) — génération automatique recommandée

Par défaut, le système produit **Parquet + summaries**.  
Si `reporting.generate_figures=true`, le reporting génère automatiquement :

- histogramme PnL final MC (TRADES, BLOCS)
    
- histogramme MaxDD MC (TRADES, BLOCS)
    
- CDF PnL / CDF MaxDD (optionnel)
    
- heatmap année × symbol (return / maxDD)
    
- comparaison multi-capital (courbes métriques vs capital)
    

Emplacement contractuel :

`runs/phase5/<run_id>/selection/figures/` (png/svg)

---

### Résultat attendu (fin Phase 5)

À la fin de Phase 5, tu obtiens :

- une vérité mécanique PASS/FAIL par config : `pass_fail.parquet`
    
- une liste claire des configs utilisables : `finalists.parquet`
    
- des presets prêts à l’emploi : `prod_safe.yaml` + `fallback.yaml`
    
- une justification traçable : `gates.json` (+ `rejections.parquet` si activé)
    
- et les figures si `reporting.generate_figures=true`
---

  

## 15.3.1 Invariants (interdits)

  

- **Pas** de simulation de prix / funding tick-by-tick.

- **Pas** de recalcul de décisions (pas de features/scores/market_filter/allocator/risk) pendant le Monte Carlo.

- Le Monte Carlo opère **uniquement** sur des sorties backtest **figées** (Parquet).

  

---

  

## 15.3.2 Données requises (contrat minimal)

  

### A) `trades.parquet` (obligatoire pour Mode A)

  

Un **trade = open → close** (aucun fragment).

Colonnes minimales :

  

- `config_id: str`

- `symbol: str`

- `opened_ts: int` (UTC ms) **ou** `duration_ms: int`

- `closed_ts: int` (UTC ms) (si `opened_ts` présent)

- `pnl_net_usd: float` (net **fees + slippage**, signe inclus)

  

Recommandées :

  

- `fees_usd: float`

- `slippage_usd: float` (ou proxy)

- `notional_usd: float` (ou exposure/qty)

- `mae_usd: Optional[float]` (max adverse excursion)

- `mfe_usd: Optional[float]` (max favorable excursion)

- `max_dd_trade: Optional[float]` (si calculé)

- `regime_label: Optional[str]` (si vous voulez stratifier plus tard)

  

### B) `equity_curve.parquet` / `daily_pnl.parquet` (obligatoire pour Mode B)

  

Série temporelle issue du backtest, au minimum :

  

- `config_id: str`

- `ts: int` (UTC ms, granularité jour ou plus fine)

- `pnl_net_usd: float` **ou** `equity: float`

  

Recommandées :

  

- `dd: float` (drawdown)

- `exposure: float`

  

---

  

## 15.3.3 Mode A (obligatoire) — Bootstrap **par trade** (DEFAULT)

  

**Procédure :**

  

- Pour chaque `config_id` (et optionnellement par `symbol` / bucket d’assets) :

1. tirer avec remise `N_trades` trades depuis `trades.parquet`

2. créer une trajectoire en **cumulant** `pnl_net_usd` dans un **ordre aléatoire**

3. calculer une equity curve synthétique : `equity_t = equity_0 + cumsum(pnl_net_usd)`

4. calculer `MaxDD` sur cette equity curve synthétique

  

**Mesures (outputs) :**

  

- distribution du **PnL final** : mean / median / p95 / p5 / p1

- distribution du **MaxDD** : mean / median / p95 / p99

- `P(MaxDD > dd_max)` (dd_max issu de cfg/hard limit)

- `P(PnL_final < 0)`

- optionnel si calculable : distribution de `PF`, `turnover`

  

---

  

## 15.3.4 Mode B (obligatoire) — Bootstrap **par blocs** (régimes longs)

  

**Motif :** préserver les régimes longs (carry stable multi-jours, crashes multi-semaines).

  

**Paramètre figé par défaut :**

  

- `block_size_days = 7`

  

**Procédure :**

  

1. Construire une série `block_pnl` (ex : somme des `daily_pnl` sur fenêtres de 7 jours), par `config_id`.

2. Tirer avec remise `M_blocks` blocs.

3. Cumuler `block_pnl` pour créer une trajectoire (equity synthétique) et calculer `MaxDD`.

  

**Mesures (outputs) :**

  

- mêmes mesures que Mode A :

- distribution PnL final

- distribution MaxDD

- percentiles p5/p1

- `P(MaxDD > dd_max)`, `P(PnL_final < 0)`

  

---

  

## 15.3.5 Reproductibilité (obligatoire)

  

Chaque run Monte Carlo **DOIT** écrire :

  

- `mc_results.parquet`

1 ligne par tirage, au minimum :

- `run_id`, `config_id`, `mode` (`TRADE` | `BLOCK`)

- `seed`

- `pnl_final`

- `max_dd`

- (optionnel) `pf`, `turnover`, autres métriques

- `mc_summary.parquet`

agrégations par `config_id` + `mode` :

- mean/median/p95/p5/p1 sur `pnl_final`

- mean/median/p95/p99 sur `max_dd`

- `P(MaxDD > dd_max)`

- `P(PnL_final < 0)`

- `manifest.json` (obligatoire, sinon run invalide) :

- `run_id`

- `git_hash`

- `seed_base`

- `n_draws`

- `mode` (TRADE/BLOCK ou BOTH)

- `block_size_days` (si BLOCK)

- `scope` (années, assets, période exacte)

- `config_ids`

- références fichiers inputs (paths + checksum si possible)

  

**Règle :** sans `manifest.json` complet → run **non valide** (non comparable / non reproductible).

---


## 16) Reporting, artefacts et visualisations

Cette section définit **les sorties officielles du système**.  
Tout ce qui est produit ici est **stable, traçable et comparable entre runs**.

Aucune visualisation n’est requise pour la validité d’un run :  
les **artefacts de données** (Parquet + manifest) sont la **source de vérité**.

---

### 16.1 Artefacts de données (obligatoires)

Produits à partir de la **Phase 4** et conservés pour audit, comparaison et replay.

- `trades.parquet`  
    Liste normalisée des trades (open → close) :
    
    - symbol
        
    - timestamps open/close
        
    - pnl_net (fees + slippage inclus)
        
    - durée
        
    - exposure / notional
        
    - reasons (codifiées)
        
- `equity_curve.parquet`  
    Série temporelle de l’equity :
    
    - `ts`
        
    - `equity`
        
- `drawdown_curve.parquet`  
    Série temporelle du drawdown :
    
    - `ts`
        
    - `dd`
        
- `per_year_per_asset.parquet`  
    KPI agrégés par année et par actif :
    
    - return
        
    - maxDD
        
    - PF
        
    - turnover
        
    - hitrate
        
    - time-in-trade
        
- `reasons.parquet`  
    Histogrammes et timelines des `ReasonCodes`  
    (audit des décisions et garde-fous)
    

---

### 16.2 Visualisations (optionnelles, non bloquantes)

Les visualisations sont **des artefacts de présentation**, jamais des entrées de décision.

Elles peuvent être :

- générées automatiquement par un module de reporting,
    
- ou produites a posteriori via scripts externes (pandas / numpy / matplotlib).
    

Lorsqu’elles sont générées, elles sont stockées sous :

`runs/<phase>/<run_id>/figures/`

**Visualisations minimales recommandées**

- courbe **equity + drawdown**
    
- heatmap **année × symbol**
    
- scatter **PnL vs durée de trade**
    
- timeline des activations :
    
    - `NO_TRADE_RULE_OF_GOLD`
        
    - `MARKET_DEFENSIVE`
        
    - `RISK_OFF`
        

---

### 16.3 Reporting Monte Carlo (Phase 5)

Pour les runs Monte Carlo, les artefacts canoniques sont :

- `mc_results.parquet` (1 ligne par tirage)
    
- `mc_summary.parquet` (agrégations par config / mode)
    
- `manifest.json` (seed, scope, inputs, paramètres)
    

La génération de figures Monte Carlo est **optionnelle** :

- histogrammes PnL final,
    
- histogrammes MaxDD,
    
- CDF / percentiles.
    

Si activée, elles sont stockées sous :

`runs/<phase>/<run_id>/monte_carlo/figures/`

---

### 16.4 Principe fondamental

- Les **données** (Parquet + manifest) sont la vérité.
    
- Les **figures** sont des aides à la lecture.
    
- Aucun run n’est invalide **en l’absence de visualisations**.
    
- Toute comparaison, audit ou décision doit pouvoir se faire **sans images**.
  

---

  

## 17) Telegram (pilotage client)

  

### 17.1 Objectif

  

Pilotage depuis téléphone :

  

- run / stop / risk_off / resume

- status

- alertes essentielles (licence, kill switch, crash regime)

  

### 17.2 Paramètres

  

- telegram.enabled: bool

- telegram.bot_token: str

- telegram.allowed_chat_ids: list[int]

- telegram.command_prefix: "/" (figé)

- telegram.rate_limit_sec: int

  

### 17.3 Commandes (contrat)

  

- /status

- /run

- /risk_off

- /pause_entries

- /resume

- /stop

- /help

  

Sécurité :

  

- chat_id non autorisé : ignorer + log TELEGRAM_UNAUTHORIZED

- chaque commande : log TELEGRAM_COMMAND_RECEIVED + audit ledger/control

  

---

  

## 18) Observabilité et replay

  

### 18.1.0 Contrat minimal Phase 1 (stable, non négociable)

  

Chaque record JSONL (1 ligne par cycle) contient au minimum :

  

- `ts`

- `symbol`

- `meta.run_id`

- `meta.mode` (backtest|live)

- `decision.action`, `decision.market_mode`, `decision.target_exposure`

- `decision.reasons` (liste ReasonCode)

- `features_snapshot` (subset)

- `scores_snapshot` (subset)

  

### 18.1 Logs JSONL (1 ligne par cycle)

  

Chaque record contient au minimum :

  

- ts, meta.run_id, meta.mode, meta.symbols_active

- bot_state, market_mode

- decision.action, target_exposure, reasons

- features_snapshot (subset)

- scores_snapshot (subset)

- execution summary (counts, ids, retries)

- portfolio summary (equity, dd, exposure)

- control flags (risk_off/pause_entries)

  

### 18.2 Replay minimal (Phase 1)

  

- parse JSON par ligne

- valide ts, meta.run_id

- pas d’interprétation obligatoire

Le replay est **opaque** : il valide le contrat (ts/symbol/run_id) mais n’impose aucune interprétation métier en Phase 1.

  
  

# ARBORESCENCE

  

Tu peux push main ce qui marche, le reste ne le fait pas direct.

  

project-root/

- pyproject.toml

- README.md

- SPEC.md

- ROADMAP.md

- .gitignore

- docs/

- STRATEGY_CONTRACT_V1.md

- DEPLOYMENT_CONTRACT.md

- IP_PROTECTION_CONTRACT.md

- VISION.md

- FEATURES.md

- .env.example

- funding_bot_cli.py

- funding_bot/

- config/

- domain/

- data/

- stats/

- features/

- scores/

- strategy/

- risk/

- execution/ (Phase 2+)

- state/

- runners/

- observability/

- backtest/

- tests/

- runs/ (logs, replay, reports)

- docker/ (Phase packaging)

- infra/ (licence service, deploy configs)

  

---

  

## 19) Déploiement, distribution client & readiness production

Voir aussi :

- [`docs/DEPLOYMENT_CONTRACT.md`](docs/DEPLOYMENT_CONTRACT.md)
- [`docs/IP_PROTECTION_CONTRACT.md`](docs/IP_PROTECTION_CONTRACT.md)

### 19.0 Décision de design

Le déploiement retenu est un **hybride** :

- le bloc produit vendable reste la base : Docker / `.tar.zst`, licence online, anti-partage, révocation, BTCPay, livraison automatique ;
- le bloc production readiness devient obligatoire : GitHub propre, CI, scans sécurité, migrations DB, workers séparés, staging/prod, monitoring, backups et rollback ;
- le bloc protection IP devient explicite : source absent, coeur critique compilé, watermark, licence online et révocation.

Conclusion : l’option “produit vendable minimal” seule est insuffisante pour du vrai argent. L’option “CI/security/ops” seule ne vend pas le produit. Il faut les deux.

### 19.1 Objectifs produit vendable

- Installation client simple : `chmod +x install.sh && ./install.sh`.
- Code source non livré au client : image Docker versionnée ou archive `funding-bot-VERSION.tar.zst`.
- Anti-partage réel : licence liée à `INSTANCE_ID`, cooldown de remplacement, révocation distante.
- Délivrance automatique après paiement confirmé.
- Passage live impossible sans paper minimum 48h et confirmation explicite.

### 19.2 Discipline GitHub

- `main` = stable, démontrable, vendable.
- branches `feature/*`, `fix/*`, `experiment/*`.
- commits atomiques, message clair, pas de secrets dans l’historique.
- `README.md`, `SPEC.md`, `ROADMAP.md`, `.env.example` et runbooks doivent rester à jour avant merge.
- chaque release vendable porte un tag Git et une version Docker identique.

### 19.3 GitHub Actions obligatoires

Avant merge/release :

- lint ;
- format check ;
- typecheck ;
- tests unitaires ;
- tests intégration critiques ;
- build package ;
- build Docker ;
- smoke test Docker ;
- vérification que `.env.example` couvre les variables obligatoires.

Un échec CI bloque la release.

### 19.4 Sécurité supply-chain

Gates minimum :

- secret scan activé côté GitHub + vérification locale avant push ;
- Dependabot alerts/security updates ;
- CodeQL ou équivalent pour code scanning ;
- scan image Docker via Docker Scout ou Trivy ;
- dépendances pinées ou bornées ;
- permissions GitHub Actions minimales (`GITHUB_TOKEN` en read par défaut, élévation job par job) ;
- aucune clé exchange, Supabase, BTCPay, Telegram ou licence dans le repo, les logs CI ou les artefacts.

### 19.5 Docker & packaging client

- `Dockerfile` production multi-stage, image minimale, process non-root, healthcheck.
- `docker-compose.yml` local/client.
- `.env.example` complet, sans secret réel.
- volumes persistants :
  - `runs/` pour logs/replay/reports ;
  - `ledger/` pour SQLite/recovery.
- export offline supporté :
  - `docker save funding-bot:VERSION | zstd -19 -o funding-bot-VERSION.tar.zst`
  - `zstd -d funding-bot-VERSION.tar.zst -c | docker load`
- option registre privé possible, mais le fallback `.tar.zst` reste requis.

### 19.5.1 Protection IP du package prod

Le package client prod est considéré comme inspectable. La sécurité ne repose jamais sur Docker seul.

Exigences :

- aucun source `.py` du coeur stratégie/exécution dans l’image prod ;
- coeur critique compilé via Nuitka ou Cython ;
- PyInstaller seul non accepté comme protection IP ;
- aucune trace `.git`, tests, notebooks, datasets privés, `.env` ou artefacts build ;
- package watermarké avec `PACKAGE_ID`, `BUILD_ID`, version, commit hash ;
- SHA256 archive conservé côté serveur ;
- fuite package -> identification watermark -> révocation licence -> rotation download version.

Principe : rendre le reverse coûteux et traçable, jamais promettre qu’il est impossible.

### 19.6 Licence online

Service licence minimal : FastAPI sur Render (ou équivalent) + Supabase Postgres.

Checks bot :

- au démarrage ;
- puis toutes les `LICENSE_CHECK_SEC` secondes.

Statuts serveur :

- `ok`
- `ok_admin`
- `revoked`
- `expired`
- `overused`
- `not_found`

Réactions bot :

- `ok` / `ok_admin` -> continue ;
- serveur unreachable pendant grace -> stop nouvelles entrées, CLOSE autorisé si nécessaire ;
- serveur unreachable hors grace -> stop ;
- `revoked` / `expired` / `overused` / `not_found` -> `RISK_OFF`, close positions best effort, stop.

### 19.7 Paiement & délivrance

Flow :

1. client arrive sur Wix, choisit une offre ;
2. email obligatoire + plan ;
3. Wix appelle `POST /v1/order/create` ;
4. backend crée une invoice BTCPay ;
5. client paie ;
6. webhook BTCPay idempotent confirme le paiement ;
7. backend crée la licence, marque `orders.status=fulfilled`, attache `download_version` ;
8. page Merci lit `GET /v1/order/status?order_id=...` ;
9. email fallback envoyé avec licence, lien de téléchargement et instructions.

Invariant : `orders` est la source de vérité paiement, `licenses` est la source de vérité d’usage.

### 19.8 DB Supabase

Tables minimales :

- `licenses`
- `orders`
- `audit_events` recommandé avant prod

Exigences :

- migrations versionnées sous `infra/supabase/migrations/` ;
- seed minimal sans secret ;
- `btcpay_invoice_id` unique pour idempotence webhook ;
- RLS activée sur toute table exposée dans `public` ;
- clé `service_role` uniquement côté backend, jamais côté client/Wix/bot ;
- backups documentés ;
- restore drill validé avant prod ;
- PITR recommandé dès que le volume ou le revenu justifie une perte maximale inférieure à 24h.

### 19.9 Services séparés

Séparer les responsabilités :

- `license-api` : verify, order status, health ;
- `payment-webhook` : réception BTCPay + idempotence ;
- `delivery-worker` : email, lien expirable, génération licence ;
- `ops-cron` : expirations, audits, cleanup, checks backups.

Objectif : un webhook lent ou un email en erreur ne doit pas casser `/v1/verify`.

### 19.10 Environnements

Local :

- Docker + docker-compose ;
- secrets en `.env`, jamais en dur ;
- replay/paper utilisables sans argent réel.

Staging :

- même topologie que prod ;
- clés exchange paper ou sous-compte dédié ;
- paper trading 24/7 ;
- alertes activées ;
- paiement/licence testés en sandbox ou montant réduit.

Prod :

- argent réel ;
- compte/sous-compte dédié par venue et entité éligibles ;
- clés API séparées ;
- paramètres hard limits verrouillés ;
- `MODE=paper` par défaut côté client jusqu’à paper minimum 48h ;
- passage live uniquement par confirmation explicite.

### 19.11 Monitoring, backups & rollback

Monitoring minimum :

- Sentry FastAPI ;
- logs structurés ;
- endpoint `/health` ;
- uptime monitor ;
- alertes Telegram/email sur licence, webhook, DB, crash, kill switch.

Backups :

- backups Supabase suivis ;
- procédure restore documentée ;
- test de restauration avant prod puis périodique ;
- export logique off-site si besoin.

Rollback :

- tag Git release ;
- image Docker versionnée ;
- archive `.tar.zst` conservée ;
- rollback Render documenté ;
- migrations DB forward-only par défaut, avec plan de correction explicite ;
- rollback client possible en repointant `CURRENT_DOWNLOAD_VERSION`.

### 19.12 Definition of Done déploiement

- CI verte : lint, typecheck, tests, build, Docker smoke.
- Secret scan, dependency scan, code scan et Docker scan passés.
- IP gate passé : pas de source sensible, pas de `.git`, pas de tests, pas de `.env` dans l’image prod.
- watermark package/client enregistré côté serveur.
- `.env.example` complet.
- migrations, seed et RLS validés.
- staging tourne 24/7 en paper avec alertes.
- révocation licence prouvée : instance -> `RISK_OFF` -> close best effort -> stop.
- paiement prouvé : BTCPay webhook -> order fulfilled -> licence -> email/lien.
- backup + restore drill documentés.
- rollback testé sur staging.

  

---

  

## 20) Definition of Done par phase (résumé figé)

  

Phase 0

  

- backtest 1 symbole, 1 semaine, HOLD only, logs stables, no lookahead

  

Phase 1

  

- market_filter cfg-only + règle d’or + Decision.target_exposure + replay contract + tests

  

Phase 2

  

- ledger sqlite + paper broker + idempotence + recovery + kill switch + commandes opérateur terminal + tests intégration

- préparation multi-leg v1 : `leg`, `venue`, `linked_intent_id`, détection `spot_only/perp_only/notional_mismatch`

  

Phase 3

  

- Strategy Contract v1 implémenté : long spot + short USDⓈ-M perp, funding positif net uniquement

- opportunity edge net complet : funding conservateur - fees - slippage - risk penalties - safety buffer

- allocator multi-paires + rotation rules

- min-hold économique (min cycles + break-even)

- exits v1 : funding négatif, edge decay, basis/margin/hedge drift, crash/market risk

- trades paper cohérents

- partial fills / jambe seule détectés, audités et repair/unwind

  

Phase 4

  

- calibration locale + résultats Parquet + reporting base + visualisations minimales

  

Phase 5

  

- validation globale 2019–2025 + Monte Carlo + shortlist configs robustes + fallback safe

  

Phase 6

  

- live runner + paper-live 48h par profil + passage live après gates + Telegram + fee asset manager si applicable + margin guard obligatoire pour live

  

Deployment

  

- image docker + tar.zst + doc install + licence + révocation prouvée

## 🔒 21) Règles de développement & gestion des versions (NON NÉGOCIABLE)

  

### 21.1 Principe fondamental

  

Le dépôt Git suit une règle absolue :

  

> **`main` est toujours stable, exécutable et démontrable.**

  

À tout instant :

  

- le bot sur `main` **doit tourner end-to-end**,

- les tests associés **doivent passer**,

- les backtests doivent être **reproductibles**,

- `main` représente **une version de référence fiable** (phase atteinte, version vendable ou démontrable).

  

Aucun code expérimental, incomplet ou non validé ne doit jamais être commité directement sur `main`.

  

---

  

### 21.2 Pourquoi cette règle est critique pour ce bot

  

Ce bot est :

  

- **déterministe** (mêmes inputs → mêmes décisions),

- **audit-able** (logs, replay, ReasonCodes),

- **hautement sensible** aux micro-changements (seuils, fenêtres, logique de gating).

  

Un changement apparemment mineur peut :

  

- modifier des milliers de décisions,

- biaiser des backtests,

- casser la reproductibilité,

- invalider des conclusions de calibration.

  

👉 Sans discipline Git stricte, il devient impossible de :

  

- expliquer les performances,

- comparer deux comportements,

- vendre ou défendre la stratégie.

  

---

  

### 21.3 Workflow obligatoire (branch-based development)

  

#### 1️⃣ Branche `main`

  

- Contient uniquement :

- des versions **stables**,

- correspondant à une phase validée (Phase 0, Phase 1, etc.),

- ou à une version livrable (paper/live).

- Peut être taggée :

- `phase1-stable`

- `v0.2.0`

- `prod-safe`

  

👉 `main` = **source de vérité exécutable**.

  

---

  

#### 2️⃣ Toute modification passe par une branche dédiée

  

Règle stricte :

  

> **1 idée = 1 branche**

  

Exemples :

  

- `feature/rule-of-gold`

- `feature/funding-schedule`

- `feature/allocator-multipair`

- `feature/min-hold-profitability`

- `feature/crash-regime-flag`

- `feature/fee-asset-manager`

- `experiment/new-opportunity-score`

  

Il est interdit de :

  

- mélanger plusieurs idées dans une même branche,

- développer une feature directement sur `main`.

  

---

  

#### 3️⃣ Ce qui est autorisé sur une branche

  

Sur une branche dédiée, il est autorisé de :

  

- expérimenter,

- casser le comportement,

- tester plusieurs variantes,

- lancer des backtests ciblés,

- comparer logs et décisions.

  

Une branche peut être :

  

- **fusionnée** si elle apporte une amélioration validée,

- **abandonnée/supprimée** si elle ne tient pas ses promesses.

  

👉 Supprimer une branche est un **résultat normal**, pas un échec.

  

---

  

### 21.4 Conditions obligatoires avant merge vers `main`

  

Une branche **ne peut être mergée sur `main` que si** :

  

1. Elle respecte **tous les invariants du SPEC**

- cfg-only

- no lookahead

- règle d’or intacte

- parité pipeline

2. Les **tests unitaires et/ou d’intégration passent**

3. Son impact est **compris et explicable**, notamment :

- ce que la feature change dans les décisions,

- pourquoi c’est mieux,

- ce que ça peut dégrader ou bloquer.

4. Les backtests comparatifs ont été réalisés sur un **scope validé** (années, symboles, granularité).

  

Si un de ces points est flou ou manquant → **pas de merge**.

  

---

  

### 21.5 Rollback et traçabilité

  

Grâce à ce workflow :

  

- Revenir à une version stable est trivial :

- rollback sur un tag,

- revert d’un merge précis.

- Chaque changement de comportement est traçable :

- branche dédiée,

- commits isolés,

- logs comparables.

  

👉 Le comportement du bot reste **lisible dans le temps**.

  

---

  

### 21.6 Règle d’or de développement (à mémoriser)

  

> **Le chat est jetable.

> La branche est testable.

> `main` est sacré.**

  

Aucun raisonnement implicite, aucune “mémoire du chat”, aucun “on verra plus tard” ne justifie un commit direct sur `main`.

  

---

  

### 21.7 Checklist minimale avant merge (résumé)

  

Avant toute fusion vers `main`, l’implémenteur doit pouvoir répondre clairement :

  

- ❓ Qu’est-ce que cette feature change exactement ?

- ❓ Pourquoi elle améliore le bot ?

- ❓ Qu’est-ce qu’elle pourrait casser ?

- ❓ Quels tests la couvrent ?

- ❓ Quels backtests ont été utilisés pour la valider ?

  

Sans réponses claires → **la branche reste isolée**.

  
  
  
  

## **21.8 — Règle de développement, tests et merge (workflow obligatoire)**

  

### Principe fondamental

  

La branche `main` représente **l’état stable, utilisable et non cassé du bot**.

Aucune fonctionnalité incomplète, partiellement testée ou expérimentale **ne doit jamais être poussée directement sur `main`**.

  

Toute nouvelle fonctionnalité, modification ou ajout **doit impérativement passer par un workflow en branches**, avec validation progressive.

  

---

  

### Workflow de développement obligatoire

  

#### Étape 1 — Développement en branche dédiée

  

- Chaque feature, refactor ou ajout **dispose de sa propre branche** (`feature/*`, `fix/*`, `experiment/*`).

- Aucun commit de feature ne se fait directement sur `main`.

  

---

  

#### Étape 2 — Tests en isolement (obligatoires)

  

Objectif : vérifier que la brique fonctionne seule.

  

Exemples :

  

- une feature mathématique,

- un score,

- une règle du market_filter,

- un module risk ou execution.

  

Exigences :

  

- tests unitaires passants,

- comportement attendu sur inputs contrôlés,

- aucun hack temporaire.

  

⚠️ **Cette étape seule n’autorise jamais un merge sur `main`.**

  

---

  

#### Étape 3 — Tests de la feature complète (obligatoires)

  

Objectif : vérifier que **toutes les sous-parties de la feature fonctionnent ensemble**.

  

Exemples :

  

- market_filter complet + règle d’or,

- allocator + rotation + min_hold,

- ledger + broker paper + recovery.

  

Exigences :

  

- la feature est fonctionnellement complète,

- les ReasonCodes sont cohérents,

- les logs sont lisibles et explicables.

  

⚠️ **Cette étape seule n’autorise toujours pas un merge sur `main`.**

  

---

  

#### Étape 4 — Test avec le bot complet (end-to-end) (obligatoire)

  

Objectif : vérifier que **la feature ne casse rien dans le système réel**.

  

Tests minimum requis :

  

- backtest court end-to-end (1 symbole, 1–2 semaines),

- pipeline complet exécuté :

data → features → scores → décision → exécution → logs.

  

Exigences :

  

- aucun crash,

- invariants respectés (cfg-only, no lookahead, règle d’or, idempotence),

- comportement global cohérent,

- logs exploitables.

  

---

  

### Règle de merge finale

  

✅ **Une feature ne peut être mergée sur `main` que si les 3 niveaux de test sont validés :**

  

1. tests en isolement,

2. tests de la feature complète,

3. test end-to-end avec le bot complet.

  

❌ Si un seul niveau manque → **merge interdit**.

  

---

  

### Règle mentale (non négociable)

  

> Une feature qui fonctionne seule

> **n’est pas une feature prête**.

  

> Seul le comportement du bot complet fait foi.

  
  
  
  

## Règles de collaboration (implémenteur / IA) — non négociable

  

### 1) Source de vérité

  

- **SPEC.md est canonique.**

- Toute modification de comportement / contrat / convention **doit être écrite dans SPEC.md avant** d’être codée.

- Si ce n’est pas dans le SPEC : **ne pas implémenter**.

  

### 2) Mode de communication attendu

  

- Messages **courts, factuels, orientés exécution**.

- Format obligatoire à chaque réponse :

  

**(a) Ce que je vais faire (1–3 lignes)**

**(b) Fichiers touchés (liste)**

**(c) Impact comportement (1–3 lignes)**

**(d) Tests ajoutés / modifiés (liste)**

**(e) Questions bloquantes (max 3)**

  

Interdit :

  

- “storytelling”, justifications longues, digressions.

- inventer des fonctionnalités non demandées (“nice to have”, “tant qu’à faire”, etc.).

  

### 3) Changement de scope = validation obligatoire

  

Avant de lancer une campagne backtest/calibration/validation ou d’ajouter un module majeur, l’implémenteur doit demander **et obtenir validation** sur :

  

- période(s) exacte(s) (dates/années)

- univers de symboles

- granularité (1m/5m)

- source dataset (Parquet/CSV figé vs builder API)

Sans cette validation : **pas de campagne**.

  

### 4) Garde-fous techniques (anti-dérive)

  

Tout ajout qui touche décisions/risque/exécution doit respecter :

  

- **Cfg-only** : aucun seuil/fenêtre en dur dans logique métier (tests obligatoires).

- **No lookahead** : aucune lecture de données > `ts`.

- **Funding events** : `tick.funding_rate` non-null **uniquement** aux timestamps funding event.

- **Règle d’or (C0)** : hard return + reason unique.

- **Idempotence + recovery** : aucune double exécution après crash/restart (Phase 2+).

  

### 5) Golden test (obligatoire dès Phase 1)

  

- Un mini dataset fixture (figé) + une config fixture (figée).

- Le bot génère `decisions.jsonl` (ou subset stable).

- Un test compare au snapshot attendu (hash ou fichier).

- Si le snapshot change : **explication obligatoire + update SPEC**.

  

### 6) Discipline Git

  

- `main` = toujours stable, exécutable, tests verts.

- 1 idée = 1 branche (`feature/*`, `fix/*`, `experiment/*`).

- Merge interdit si :

- tests non verts

- changement de décisions non expliqué

- invariants violés

- SPEC non mis à jour si comportement modifié

  

### 7) Principe de refus

  

Si une demande est ambiguë ou hors-SPEC :

  

- l’implémenteur répond “BLOQUANT” + 1–3 questions max.

- aucune implémentation tant que ce n’est pas clarifié et écrit dans SPEC.md.

# Test final : 
TU devra me prévenir quand on y sera afin de réalisé les 4 test suivants
### ✅ Test 1 — Parité parfaite multi-environnements

**Objectif**  
Prouver que **le même run** donne **les mêmes décisions** sur :

- Machine A (Mac)
    
- Machine B (Linux VPS)
    
- Docker local
    
- Docker cloud
    

**Test**

- même dataset Parquet
    
- même config
    
- même seed
    
- même `run_id`
    

👉 Résultat attendu :

- mêmes décisions,
    
- mêmes ReasonCodes,
    
- mêmes timestamps,
    
- mêmes Parquet outputs.
    

C’est **infiniment plus important** que 30 bots en parallèle.

---

### ✅ Test 2 — Licence & révocation en conditions réelles

**Objectif**  
Tester ce qui arrive **quand 30 clients existent**.

**À simuler** :

- 1 licence invalide
    
- 1 licence expirée
    
- 1 licence révoquée en cours de run
    

**Résultat attendu** :

- passage immédiat en `RISK_OFF`,
    
- entrées bloquées,
    
- closes autorisés,
    
- logs + audit corrects.
    

👉 C’est **là** que la vente peut casser si ce n’est pas testé.

---

### ✅ Test 3 — Stress “client réel”

**Objectif**  
Simuler les **erreurs humaines**, pas les bots.

Scénarios à tester :

- redémarrage brutal du container
    
- coupure réseau API exchange
    
- clé API invalide
    
- solde insuffisant
    
- manque d’actif de frais (si applicable)
    
- latence exchange
    

👉 Vérifier :

- idempotence OK,
    
- recovery OK,
    
- aucune double position,
    
- aucune cascade d’ordres.
    

---

### ✅ Test 4 — Limite volontaire de la stratégie (anti-crowding)

**Objectif**  
Tester la **politique de limitation commerciale**, pas la charge.

Exemples :

- Max 30 licences actives
    
- Max 5 nouvelles activations / mois
    
- Monitoring global (off-chain)
    

👉 Pas besoin de 30 bots en prod :

- une table licence suffit,
    
- un compteur d’activations suffit.
  
  
  # Annexe — Feature Research & Forecasting (Offline uniquement)

---

# 1) Philosophie générale

Le forecasting ne sert pas à :

- prédire le prix,
    
- prédire le funding futur pour trader,
    
- remplacer la logique du bot.
    

Il sert à :

- mesurer l’utilité réelle des features,
    
- améliorer la survie,
    
- renforcer les métriques robustes,
    
- réduire le tail risk,
    
- documenter les choix.
    

Le moteur runtime reste 100% déterministe.

---

# 2) Ce que le forecasting permet d’observer

Il ne dit jamais :

> “Ajoute cette feature.”

Il permet d’évaluer :

- Existe-t-il un lag utile ?
    
- La volatilité précède-t-elle les crashes ?
    
- Le spread s’élargit-il avant les drawdowns ?
    
- Un funding extrême précède-t-il une compression ?
    

Ensuite ces observations sont transformées en règles déterministes, par exemple :

if spread_percentile > 95:  
    allow_open = False

Jamais en :

if model.predict(crash_probability) > 0.7:  
    close_position()

---

# 3) Méthodologie contractuelle

## Étape 0 — Baseline figée (Core)

On définit une version stable :

- mêmes datasets
    
- mêmes années
    
- mêmes régimes
    
- mêmes seeds
    
- mêmes métriques
    

Exemple métriques Core :

|version|maxDD|worst_year|MC_p5|prob_DD_breach|turnover|
|---|---|---|---|---|---|
|core|-28%|-19%|-22%|11%|1.3|

Cette version est la référence absolue.

---

## Étape 1 — Ablation unitaire (1 feature à la fois)

On teste :

- Core
    
- Core + crash_guard
    
- Core + spread_filter
    
- Core + vol_regime
    

Exemple :

|version|maxDD|worst_year|MC_p5|prob_DD_breach|turnover|
|---|---|---|---|---|---|
|core|-28%|-19%|-22%|11%|1.3|
|core + crash_guard|-19%|-11%|-14%|4%|1.35|

Lecture :

- maxDD ↓
    
- worst_year ↓
    
- MC_p5 ↓
    
- prob DD breach ↓
    
- turnover quasi stable
    

→ amélioration claire de la survie  
→ feature retenue

---

### Exemple négatif

|version|maxDD|worst_year|MC_p5|prob_DD_breach|turnover|
|---|---|---|---|---|---|
|core|-28%|-19%|-22%|11%|1.3|
|core + feature_X|-29%|-21%|-23%|13%|1.6|

Lecture :

- maxDD pire
    
- worst_year pire
    
- MC_p5 pire
    
- prob DD breach ↑
    
- turnover ↑
    

→ augmente le churn  
→ feature supprimée

Le bot “parle” via ces chiffres.

---

# 4) Règle décisionnelle d’intégration

Pour qu’une feature soit intégrée :

1. Stabilité inter-années
    
2. Amélioration des métriques robustes
    
3. Amélioration Monte Carlo tail risk (p5/p1)
    
4. Pas d’augmentation excessive du turnover
    
5. Pas de dépendance à un seul régime
    

Si ces 5 points sont validés →  
la feature est intégrée sous forme déterministe.

Sinon → rejetée.

---

# 5) Validation obligatoire (anti-overfit)

Aucune validation random.

Walk-forward uniquement :

- Train 2022–2023 → Test 2024
    
- Train 2023–2024 → Test 2025
    

Une feature qui marche sur 2024 mais pas 2025 est rejetée.

---

# 6) Stacking contrôlé

Après validation unitaire :

- Core + A
    
- Core + B
    
- Core + A + B
    
- Core + A + B + C
    

Objectif :

- vérifier interactions
    
- éviter sur-filtrage
    
- éviter explosion du turnover
    

Une combinaison n’est valide que si elle passe :

- Macro
    
- Méso
    
- Monte Carlo trades
    
- Monte Carlo blocs
    
- Multi-capital
    

---

# 7) Ce que cela apporte réellement

Tu obtiens :

- un bot explicable
    
- une justification statistique des règles
    
- des seuils cfg-only documentés
    
- un moteur sans ML opaque
    
- une robustesse prouvée inter-années
    

Ce n’est pas de la prédiction de prix.  
C’est de la validation de robustesse structurelle.

---

# 8) Artefacts obligatoires (recherche offline)

Chaque run produit :

runs/research_forecast/<run_id>/

Contenu :

- manifest.json
    
    - années
        
    - symboles
        
    - git hash
        
    - seed
        
    - features testées
        
- ablation_results.parquet
    
- feature_utility.parquet
    
- notes.md (conclusion)
    

Sans manifest → run invalide.

---

# 9) Conclusion claire

Le forecasting sert à :

- analyser
    
- comparer
    
- éliminer
    
- justifier
    

Il ne sert jamais à :

- trader en live
    
- remplacer la logique
    
- injecter du ML opaque
    

Le moteur final reste :

- déterministe
    
- auditable
    
- reproductible
    
- cfg-only


## Addendum normatif — intégration multi-venues et gates (2026-12-10)

- V1 : même core, plusieurs adaptateurs possibles, une paire spot/perp linéaire sur la même venue par position. Première venue choisie uniquement après preuve d’éligibilité et disponibilité des données ; tester deux profils synthétiques différents avant promotion d’un adaptateur. V2 : scanner global en lecture seule et comparaison économique ; V3 : cross-venue/perp-perp séparé, hors périmètre actif.
- `FundingRateObservation` n’est jamais `FundingSettlement`. Le champ historique `tick.funding_rate` reste réservé au règlement ; les observations (taux, prochain événement, source, available_ts) alimentent la recherche sans lookahead. Les features de funding existantes doivent expliciter lequel des deux flux elles consomment. Ne pas comptabiliser un taux estimé.
- Invariants : identité venue/entité/compte/instrument/version sur events, config_id, ledger, cache et positions ; prix, quantité, multiplicateur, devise et FX typés ; calcul de marge/liquidation par venue. Aucune conversion FX, marge, fee, metadata, identité ou donnée manquante assimilée à zéro. Si un prérequis obligatoire manque : NO_ENTRY et reason stable, puis recovery autorisé si exposition existante et opération légalement permise.
- NautilusTrader = candidat à prototyper derrière nos interfaces, pas dépendance adoptée. Comparer à un adaptateur SDK officiel minimal par venue, sur les mêmes fixtures. Godzilla = idées de crowding et lifecycle, code à adapter ; Alphalens et QuantStats = offline seulement. HFTBacktest et ABIDES réservés à l'arbitrage Hyperliquid, pas d'intégration Funding V1. Voir docs/RESEARCH_INTEGRATION_AUDIT.md.
- Les règles de C0, de stop, de recovery, de ledger SQLite, de replay, de cfg-only, de pipeline unique et de validation restent inchangées. Le min-hold ne bloque jamais une réduction/sortie de sécurité. Auditer en Phase 0 la sémantique du PnL net et du buffer de coûts de §9.3 : ne pas soustraire les mêmes coûts deux fois par erreur ; un buffer de profit supplémentaire doit être nommé et documenté.
- Les seuils de hedge historiques ne sont pas automatiquement transposés à la nouvelle unité ; réviser % vs fraction, tester contrats avec multiplicateur et cas de basis. Le changement de métrique et l'horizon H sont à confirmer avant implémentation, avec golden tests.
- Aucun backtest historique sans validation explicite du scope dataset (§2.4). Aucun accès live ni trading sans gates de readiness, restrictions locales, droits du compte, validation des règles de contrat, paper 48h par profil (minimum opérationnel, pas preuve de rendement).


## Addendum normatif — contrats individuels (revue 2026-12-10)

Le [MODULE_INDEX](docs/specs/MODULE_INDEX.md) et ses 15 contrats détaillent les responsabilités, interfaces/DTO proposés, formules, invariants, failure modes, métriques, persistence, cfg et tests des nouvelles briques. Ils sont des contrats de conception, pas une preuve d'implémentation. La section ReasonCodes de l'index propose les extensions à figer dans domain/enums.py en Phase 0 ; C0 conserve son hard-return à reason unique et la priorité de sécurité. Les contrats spécialisés ne remplacent ni ledger, ni RiskEngine, ni pipeline commun. Aucun adapter/venue live n'est sélectionné.

- Frais: FeeEngine versionne compte/VIP/maker/taker/discount/rebate et fee asset ; aucune fee inconnue considérée zéro. CollateralEngine traite FX/haircut et depeg ; MarginAndLiquidationEngine exige formule et tiers validés par profil. CounterpartyRiskEngine impose caps par venue/entité/groupe avec réservations ; LiquidityEngine évalue profondeur, IOC et capacité avant sizing.
- CrowdingEngine calcule les cinq facteurs Godzilla en OFF/SHADOW par défaut, ENFORCED seulement sur policy approuvée après ablation OOS ; ALLOW/REDUCE/BLOCK ne peut que restreindre RiskEngine, jamais outrepasser C0. InstrumentLifecycleEngine est une garde d'univers obligatoire, indépendante de la valeur prédictive. Alphalens et QuantStats restent offline. NautilusTrader est candidat par venue derrière les interfaces ; SDK officiel minimal baseline. HFTBacktest/ABIDES hors Funding V1.
- Les règles de couverture en base units, unités de drift, H, coûts min-hold et paramètres chiffrés sont explicitement ouverts à validation Phase -1/0 avant code ; pas de migration silencieuse. Les profils et formules exactes par venue sont des dossiers de preuve à produire avant admission. Les tests nommés dans les contrats sont non exécutés.
