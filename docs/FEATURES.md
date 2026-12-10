### Features (au total) — ce que le bot sait faire, par couches

> Révision 2026-12-10 : inventaire cible, pas implémentation. Voir [EXCHANGE_ADAPTER_CONTRACT.md](EXCHANGE_ADAPTER_CONTRACT.md) et [RESEARCH_INTEGRATION_AUDIT.md](RESEARCH_INTEGRATION_AUDIT.md).

#### A) Core (toujours présent, commun backtest/paper/live)

1. **Pipeline déterministe unique**


- data → integrity → cache → features → scores → risk → decision → execution → ledger → portfolio → logs

- aucune fuite temporelle (features lisent uniquement l’historique <= ts)


2. **Contrats stables**


- `MarketTick`, `Features`, `Scores`, `MarketAssessment`, `Decision`, `OrderRequest/Ack/Fill`, `PortfolioState`

- enums stables : `BotState`, `MarketMode`, `Action`, `ReasonCode`


3. **Observabilité vendable**


- logs JSONL stricts : 1 ligne par cycle

- replay possible à partir des logs (plus tard : module `replay`)


4. **State machine runtime**


- INIT → PRECHECK → RUNNING → (RISK_OFF | STOPPING) → STOPPED

- STOPPING = cancel + best effort close


---

#### B) Data / Backtest / Live (les 2 runners)

5. **Backtest runner time-driven**


- avance dans le temps via `Clock` (UTC ms)

- stream ticks depuis dataset (adaptateur dataset venue-aware)

- applique exactement le même engine que le live (parité)


6. **Live runner real-time**


- stream ticks en temps réel via API de la venue configurée et autorisée

- même pipeline, seule la source data change


7. **Capability-driven**


- `DataSource.capabilities()` annonce : OI dispo / bid-ask dispo / volume spot dispo…

- les features restent optionnelles si la donnée n’existe pas


---

#### C) Data integrity (hard gate)

8. **Détection qualité données**


- trous (gaps), désalignements, funding en retard, timestamps incohérents

- modes dégradés possibles (RISK_OFF / NO_TRADE selon gravité)


---

#### D) Features (facts déterministes)

9. **Funding**


- `funding_raw`

- `funding_delta`

- `funding_z_ewma`

- `funding_percentile`

- `funding_time_at_extreme`


10. **Open interest / Positioning (si dispo)**


- `oi_raw`, `oi_delta`

- optionnel : `oi_z_ewma`, `oi_percentile`

- optionnel : long/short ratio si dispo


11. **Price structure**


- `realized_vol` (short/long)

- `range_compression`

- `wickiness`

- `dist_vwap`


12. **Microstructure (si dispo)**


- `volume_spot`, `volume_percentile`

- `spread`, `spread_percentile`

- `slippage_proxy`


13. **Système (runtime)**


- `equity`, `pnl_net`

- `dd_daily`, `dd_global`

- `turnover`

- `exposure`, `leverage`

- `cooldown_active`


---

#### E) Stats / Normalisation (math uniquement)

14. **EWMA niveau**


- mean/std/zscore (utilisé pour funding_z, oi_z, volume_z…)


15. **Rolling structure**


- percentiles

- corr glissante (funding ↔ price/OI/volume)

- time-at-extreme

- fenêtres short/long


16. **Robustesse numérique**


- eps, clamp, guardrails


---

#### F) Scores (résumés explicables, jamais décision directe)

17. **compression_score** (0..1)

18. **decorrelation_score** (0..1)

19. **dominance_score** (0..1)

20. **microstructure_score** (0..1)


---

#### G) Market safety layer (le filtre “survie”)

21. **Framework 3 questions**


- marché “chargé” ?

- seuil proche (compression / structure) ?

- frein actif ?


22. **Règle d’or**


- funding élevé + compression + décorrélation ⇒ `MARKET_NO_TRADE`


Sortie : `MARKET_OK / MARKET_DEFENSIVE / MARKET_NO_TRADE` + reasons.

---

#### H) Risk engine (hard limits + cooldown)

23. **Caps**


- max leverage / exposure / positions


24. **Cooldown**


- post-event / post-exit / post-anomaly


25. **Kill switch**


- drawdown > seuil → STOPPING → STOPPED

- best effort close + cancel


---

#### I) Execution + Ledger (restart-safe)

26. **Ledger SQLite obligatoire**


- orders, fills, client_order_id, last_ts

- audit + recovery


27. **Idempotence**


- `client_order_id` déterministe

- bucket par tick

- même décision ≠ double ordre


28. **Paper broker**


- fees maker/taker

- slippage

- funding appliqué seulement aux règlements du schedule versionné par instrument ; observation indicative distincte, aucune cadence 8h imposée

- PnL plausible


29. **Broker par venue (live)**


- impl réelle `place/cancel/sync`

- recovery via ledger


---

#### J) Stratégie opportunity (après que safety/execution soient solides)

30. **Strategy Contract v1 — cash & carry spot/perp**


- scope v1 : Spot + perpetual linéaire sur une même venue éligible

- construction unique : long spot + short perp

- hedge cible : `hedge_ratio_target = 1.0` ; convention base units proposée pour les contrats linéaires, à valider

- funding négatif, cross-exchange, DEX/CEX, perp/perp et short spot exclus en v1

- `MARKET_OK` requis pour nouvelle entrée ; `MARKET_DEFENSIVE` bloque tout nouvel `OPEN`


31. **Opportunity carry / cash&carry nette**


- génère OPEN/CLOSE/ROTATE

- jamais si MARKET_NO_TRADE

- jamais en nouvelle entrée si MARKET_DEFENSIVE en v1

- calcule :

    - `expected_funding_gross_usd`

    - `roundtrip_fees_usd`

    - `roundtrip_slippage_usd`

    - `risk_penalty_usd`

    - `expected_net_edge_usd`

    - `expected_net_edge_bps`

- ouvre uniquement si edge net attendu > seuils config


32. **Execution multi-leg v1**


- ouverture : `spot_buy` puis `perp_short`

- fermeture : `perp_close` puis `spot_sell`

- ordres v1 : `LIMIT IOC` avec slippage cap

- aucune jambe seule volontaire

- `client_order_id` déterministe + `linked_intent_id`


33. **Leg mismatch / partial fills**


- détecte :

    - `spot_only`

    - `perp_only`

    - `notional_mismatch`

    - `unknown_fill_state`

    - `unknown_order_state`

- déclenche repair/unwind immédiat

- escalade en STOPPING si non résolu après seuil cfg


34. **Sizing adaptatif**


- 0 / 25 / 50 / 100% selon market_mode + risk_state


35. **Exits propres v1**


- funding négatif hard / persistant

- edge net négatif persistant

- basis hard

- hedge drift hard

- margin / liquidation guard

- leg mismatch

- normalisation (z/pctl), uniquement si économique

- timeouts

- cooldown post-exit

36. **Basis / hedge / margin guards**


- `basis`, `basis_percentile`, `basis_z_ewma`

- `hedge_drift_pct`

- `liquidation_distance_pct` si disponible/calculable

- actions cfg-only : reduce, close, risk_off, stop


---

#### K) Validation / calibration

37. **Backtests sérieux**


- multi-assets

- 2019→2025

- par année / par actif / par régime vol

- sous-périodes aléatoires


38. **Walk-forward**


- train → validate futur → glisser


39. **Grid search**


- windows, seuils relatifs, cooldowns


40. **Stress tests / Monte Carlo**


- slippage bruité

- trous de données

- randomisation fills/latence

- distribution PnL, MaxDD, worst-case percentiles


---

#### L) Déploiement / distribution / opérations

41. **GitHub & CI**

- branches propres

- commits atomiques

- GitHub Actions : lint, format check, typecheck, tests, build, Docker smoke

- `.env.example` complet


42. **Security gates**

- secret scan

- dependency scan

- CodeQL ou équivalent

- Docker scan

- permissions CI minimales


43. **Docker client**

- Dockerfile prod

- docker-compose local/client

- image versionnée

- export `.tar.zst`

- install `1 commande`


44. **Protection IP / anti-reverse pragmatique**

- source sensible absent du package prod

- coeur critique compilé via Nuitka ou Cython

- PyInstaller seul non suffisant

- image sans `.git`, tests, notebooks, `.env`

- watermark `PACKAGE_ID` / `BUILD_ID`

- SHA256 archive

- leak response : identifier, révoquer, rebuild


45. **Licence / anti-partage**

- vérification licence au boot

- heartbeat périodique

- binding `LICENSE_KEY -> INSTANCE_ID`

- révocation distante

- grace period réseau

- statut KO -> `RISK_OFF`, close best effort, stop


46. **Paiement / delivery**

- Wix collecte email + plan

- BTCPay invoice

- webhook idempotent

- table `orders`

- table `licenses`

- lien download expirable + email fallback


47. **DB / ops**

- migrations Supabase

- seed sans secret

- RLS

- backups

- restore drill

- audit events


48. **Monitoring / rollback**

- Sentry FastAPI

- logs structurés

- uptime monitor

- alertes Telegram/email

- rollback Render

- rollback image client via version


---

## Ce que le bot “doit faire” au final (résumé fonctionnel)

1. **Ingérer** des ticks (dataset ou live) sans fuite temporelle.

2. **Valider l’intégrité** (hard gate).

3. **Calculer features** (facts) + **stats** (EWMA/rolling/corr).

4. **Produire scores** (résumés) puis **évaluer market_mode** (3Q + règle d’or).

5. **Appliquer risk engine** (caps, cooldown, kill switch).

6. **Décider** (arbre déterministe) : HOLD/SKIP/OPEN/CLOSE/ROTATE.

7. **Exécuter** via broker (paper/live) avec **ledger SQLite** (idempotence + recovery).

8. **Mettre à jour portfolio** (equity/pnl/dd) et **logger** chaque cycle.

9. **Rejouer / auditer** : logs + ledger permettent de prouver “pourquoi” et “quoi”.

10. **Se déployer proprement** : Docker, source sensible absent, coeur compilé, watermark, licence, paiement, CI/security gates, backups et rollback permettent une distribution vendable et opérable.


---

## Est-ce qu’on pourra tester sur des datasets puis le lancer en réel ?

Oui, et c’est précisément l’objectif de l’architecture.

### 1) Tests sur datasets (backtest)

- Backtest runner lit des datasets figés par venue et avance “dans le temps”

- Même pipeline que le live

- Donc tu peux :

    - backtester 2019–2025

    - comparer régimes

    - faire walk-forward

    - faire grid search + stress tests


Condition : dataset doit contenir (au minimum) prix/funding. OI/volume/bid-ask = bonus.

### 2) Paper en conditions réelles (paper-live)

- Live runner + execution_mode=PAPER

- Données live + exécution simulée

- Protocole 48h “zéro crash” avant passage live


### 3) Passage en réel (live)

- Live runner + execution_mode=LIVE

- Même engine, seul le broker change (paper → venue_broker)

- Ledger SQLite obligatoire = restart-safe et anti-doublon


---

## Ce qui est non négociable avant live

- Ledger SQLite complet + recovery

- Idempotence client_order_id

- Kill switch testé (drawdown)

- Paper test 48h minimum par profil sans crash

- Logs corrects + replay possible (au moins via logs)

- CI/security gates verts

- IP gate vert : source sensible absent + watermark enregistré

- Staging paper 24/7 avec monitoring

- Backup + restore drill validés

- Rollback testé sur staging


## M) Extensions retenues / candidates (2026-12-10)

- Core : VenueProfile, InstrumentKey/PairKey, schedule versionné, observations et règlements distincts, unités base/quote/settlement, capabilities d'exécution/marge/permissions ; journal de provenance et eligibility. Garde lifecycle (delisting, suspension, changement contractuel, frais, intervalle, marge) inspirée de Godzilla, fail-closed pour nouvelles entrées.
- Facteurs crowding candidats : OI notionnel/capitalisation circulante, volume perp/spot comparable, âge de listing et funding annualisé par schedule. Aucun seuil Godzilla repris ; identités exactes, données point-in-time, données absentes explicites ; shadow jusqu'à validation d'ablation.
- Broker : NautilusTrader vs SDK officiel minimal derrière interfaces ; aucun moteur externe ne décide le hedge ou le recovery. Fee asset manager optionnel, désactivé par défaut.
- Offline : Alphalens-inspired IC/quantiles/turnover, labels PnL net et risque de queue de distribution, ablation walk-forward ; QuantStats pour reporting sur rendements de l'equity réelle, sans annualisation 252 implicite ; D-Tale local facultatif, GS Quant référence uniquement.
- Hors Funding V1 : HFTBacktest, ABIDES, Godzilla C++ core, HeraclesQL, Notebooker, Gryphon, Empyrical comme dépendance, arbitrage cross-venue, perp/perp.


## N) Contrats individuels et statut

Les responsabilités détaillées sont dans [MODULE_INDEX](specs/MODULE_INDEX.md). En particulier FeeEngine (VIP/rebates/fee asset), CollateralEngine (FX/haircuts/depeg), MarginAndLiquidationEngine (formules spécifiques), CounterpartyRiskEngine (caps venue/entité/groupe), LiquidityEngine (book walk/capacité), Crowd/Lifecycle, FactorValidation et Performance. Tous sont des contrats, pas du code. Crowd features en shadow avant promotion, lifecycle fail-closed, research offline. Les tests identifiés et la roadmap définissent les preuves attendues.
