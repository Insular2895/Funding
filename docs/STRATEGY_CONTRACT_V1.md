# Strategy Contract v1 — Cash & Carry Spot/Perp

> Révision 2026-12-10 : la V1 n'est plus Binance-only. Les faits/source Binance historiques ci-dessous ne valent que pour le profil concerné ; chaque venue exige sa propre preuve. Voir [contrat adaptateurs](EXCHANGE_ADAPTER_CONTRACT.md) et [audit intégrations](RESEARCH_INTEGRATION_AUDIT.md).

Statut : document de traçabilité harmonisé. Les règles validées et intégrées vivent désormais dans `SPEC.md` section `3.11`. Les seuils marqués `null` ou `À calibrer` restent à décider par backtest/paper-live.

Objectif : transformer la vision "cash & carry funding" en règles décidables, testables et auditables, avec une séparation stricte entre :

- les faits vérifiés par sources officielles ;
- les résultats de recherche financière ;
- les recommandations d'ingénierie à valider par backtest/paper-live.

Ce document ne promet pas de rentabilité. Il définit les conditions minimales pour éviter les erreurs de conception classiques : mauvais signe du funding, jambe nue, coûts sous-estimés, overfit, liquidation, data leakage, ou exécution non réconciliable.

---

## 1) Résumé de décision recommandé

| Sujet | Recommandation v1 | Statut |
|---|---|---|
| Exchange | Multi-adapter, chaque position same-venue | Direction V1 approuvée ; aucune venue live validée |
| Marchés | Spot + perpetual linéaire, unités/settlement compatibles | Intégré SPEC v1 |
| Construction | Long spot + short perp | Validé / intégré |
| Direction funding | Ouvrir seulement sur funding positif net | Intégré SPEC v1 |
| Hedge | Cible 1.0 en unités du sous-jacent pour linéaires ; métrique notionnelle diagnostic | Correction proposée, à valider avant code |
| Leverage | Faible, `1x` à `2x` au départ | Recommandé, seuil à calibrer |
| Margin | Isolated margin par position perp, avec buffer strict | Recommandé, policy à valider avant live |
| Entry market mode | `MARKET_OK` uniquement en v1 | Intégré SPEC v1 |
| Execution | ordres agressifs contrôlés, type limit IOC avec slippage cap | Intégré SPEC v1 |
| Ouverture jambes | buy spot d'abord, short perp ensuite | Intégré SPEC v1 |
| Fermeture jambes | close perp d'abord, sell spot ensuite | Intégré SPEC v1 |
| Funding event | pas d'ouverture/fermeture volontaire dans une fenêtre autour du funding event | Intégré SPEC v1, durée à calibrer |
| Partial fill | état dégradé, réparation ou unwind immédiat | Intégré SPEC v1 |
| Validation | walk-forward + stress costs + Monte Carlo + pass/fail gates | Intégré SPEC v1 |

---

## 2) Niveau de véracité des affirmations

| Niveau | Signification | Exemple |
|---|---|---|
| Source officielle | Règle documentée par exchange ou API officielle | funding positif : longs paient shorts |
| Recherche financière | Résultat académique ou papier ouvert, utile mais dépendant de l'échantillon | l'overfit augmente avec le nombre de configs testées |
| Recommandation d'ingénierie | Choix prudent déduit des contraintes d'exécution | acheter le spot avant de shorter le perp |
| À prouver localement | Hypothèse qui doit être validée par backtest/paper-live | seuil minimum de funding net |

---

## 3) Faits vérifiés

### 3.1 Funding : signe et sens économique

Règle vérifiée :

```text
funding_rate > 0
=> longs perpetual paient shorts perpetual

funding_rate < 0
=> shorts perpetual paient longs perpetual
```

Sources :

- Binance Academy explique que le funding est un paiement périodique entre longs et shorts, et que lorsque le funding est positif les longs paient les shorts ; lorsqu'il est négatif les shorts paient les longs.
- Bybit et OKX documentent la même convention.

Conséquence pour v1 :

```text
Pour capter un funding positif :
long spot + short perpetual
```

### 3.2 Funding : formule de paiement

Règle vérifiée :

```text
funding_fee = position_value * funding_rate
```

Pour une position short perp, avec funding positif, le bot reçoit le funding.

Conséquence pour v1 :

```text
funding_gross_usd = abs(perp_notional_usd) * funding_rate
```

Le calcul doit utiliser le notional perp réel et le mark price associé au funding event.

### 3.3 Funding schedule : ne pas supposer 8h partout

Règle vérifiée :

- Binance fournit un endpoint `fundingInfo` avec `fundingIntervalHours`, cap et floor ajustés pour certains symboles.
- Bybit précise que chaque paire peut avoir des intervalles et limites différents.
- OKX indique que le défaut est 8h, mais que certains contrats peuvent être à 1h, 2h ou 4h, et que les horaires peuvent être ajustés.

Conséquence pour v1 :

```text
Le funding schedule est une propriété venue/symbole.
Il ne doit jamais être choisi par la stratégie.
```

Implémentation :

- récupérer ou valider l'intervalle et les échéances explicites par venue/instrument/version, y compris les changements historiques ;
- stocker `funding_event_ts` explicites ;
- réserver `tick.funding_rate` aux événements de règlement, et stocker les observations indicatives séparément avec available_ts ;
- invalider le run si le schedule est inconnu ou incohérent.

### 3.4 Contraintes d'ordre — Binance comme exemple historique

Règle vérifiée :

Les ordres doivent respecter les filtres exchange : `PRICE_FILTER`, `LOT_SIZE`, `MARKET_LOT_SIZE`, `MIN_NOTIONAL`, `PERCENT_PRICE`, etc.

Conséquence pour v1 :

Avant tout ordre :

```text
price arrondi au tickSize
quantity arrondie au stepSize
notional >= minNotional
quantity dans minQty/maxQty
prix dans bornes percent_price si applicable
```

Un symbole dont les contraintes ne sont pas chargées ou validées est `NO_TRADE`.

### 3.5 Fees et commission

Règle vérifiée :

Binance expose les commissions futures par symbole via l'endpoint `commissionRate`.

Conséquence pour v1 :

Les fees ne doivent pas être hardcodées dans la logique stratégie. Elles doivent venir :

- de l'API compte en live/paper-live ;
- d'un snapshot/version config en backtest ;
- ou d'un modèle explicitement conservateur.

### 3.6 Margin, liquidation, maintenance

Règle vérifiée :

Binance expose les brackets notionnels, initial leverage et maintenance margin ratio via `leverageBracket`. Binance expose aussi `positionRisk`, incluant `markPrice`, `notional`, `initialMargin`, `maintMargin`, `liquidationPrice`, `adl`, etc.

Conséquence pour v1 :

Le spot hedge ne suffit pas à garantir la sécurité futures. La jambe perp peut être liquidée si la marge futures devient insuffisante.

Le bot doit donc surveiller :

```text
liquidation_distance_pct
maint_margin_ratio
position initial/maintenance margin
ADL quantile si disponible
```

### 3.7 Funding settlement : éviter les bords temporels

Règle vérifiée :

Bybit indique qu'ouvrir ou fermer dans les secondes autour du funding time ne garantit pas l'inclusion dans le cycle. OKX indique que l'assessment peut prendre du temps et être ajusté.

Conséquence pour v1 :

Même si Binance a sa propre mécanique, v1 doit être conservatrice :

```text
pas d'ouverture/fermeture volontaire dans une fenêtre autour du funding event
```

Sauf exception :

- kill switch ;
- liquidation/margin guard ;
- risk_off manuel ;
- data integrity hard fail.

Paramètres recommandés à tester :

```yaml
funding_event_no_trade_before_sec: 120
funding_event_no_trade_after_sec: 120
min_entry_lead_time_before_funding_sec: 300
```

Ces valeurs sont des recommandations d'ingénierie, pas des vérités exchange.

---

## 4) Contrat stratégique v1

### 4.1 Construction du trade

La stratégie v1 est strictement :

```text
Long spot + short USDⓈ-M perpetual
```

Exemple de paire admissible (même venue, actif sous-jacent identique, unité normalisée) :

```text
spot_leg:
  venue: configured_venue
  product: spot
  side: BUY
  asset: BASE

perp_leg:
  venue: configured_venue
  product: linear_perpetual
  side: SELL / SHORT
  contract: verified_instrument_id
```

Objectif :

```text
spot_notional_usd ~= abs(perp_notional_usd)
```

Le bot ne cherche pas à prédire le prix. Il cherche à :

1. neutraliser l'exposition directionnelle ;
2. recevoir le funding positif sur la jambe short perp ;
3. éviter les zones de marché dangereuses ;
4. sortir quand l'espérance nette devient défavorable ou que le risque dépasse les limites.

### 4.2 Interdits v1

Interdit en v1 :

- short spot ;
- perp long pour capter funding négatif ;
- cross-exchange arbitrage ;
- DEX/CEX arbitrage ;
- emprunt margin spot ;
- ouverture volontaire d'une seule jambe ;
- trade sur un symbole sans spot et perp tradables ;
- trade si exchange filters non validés ;
- trade si funding schedule inconnu.

### 4.3 Convention funding v1

Le bot ouvre uniquement si :

```text
funding_rate_expected > 0
expected_net_edge_usd > cfg.min_expected_net_edge_usd
```

Le funding négatif n'est pas exploité en v1. Si le funding devient négatif après ouverture, il devient un risque de coût.

### 4.4 Hedge ratio

Hedge v1 :

```text
hedge_ratio_notional = abs(perp_notional_usd) / spot_notional_usd
# Proposition : hedge delta en unités normalisées, à valider avant implémentation
hedge_ratio_base_units = abs(perp_delta_base) / spot_base_units
target_hedge_ratio = 1.0
residual_delta_base = spot_base_units + signed_perp_delta_base
hedge_drift_pct = abs(residual_delta_base) / target_base_units
```

Règles :

```text
hedge_drift_pct <= cfg.max_hedge_drift_warn_pct
=> position saine

hedge_drift_pct > cfg.max_hedge_drift_warn_pct
=> REBALANCE ou réduction

hedge_drift_pct > cfg.max_hedge_drift_hard_pct
=> état dégradé, CLOSE ou repair immédiat
```

### 4.5 Jambe seule / état dégradé

Une position avec une seule jambe est toujours un état dégradé :

```text
spot_only
perp_only
notional_mismatch
unknown_fill_state
unknown_order_state
```

Règles :

- `perp_only` est plus dangereux que `spot_only`, car il porte un risque de liquidation.
- `spot_only` reste un risque directionnel, mais sans liquidation futures.
- tout état dégradé doit être audité et résolu par `repair_or_unwind`.

SLA recommandé :

```yaml
max_leg_mismatch_duration_sec: 10
max_unknown_order_state_sec: 10
```

Au-delà :

```text
STOPPING best-effort close
```

---

## 5) Opportunity score v1

### 5.1 Objectif

Ne pas ouvrir parce que le funding est "positif". Ouvrir seulement si l'espérance nette couvre :

- fees spot ;
- fees perp ;
- slippage spot ;
- slippage perp ;
- coût de sortie estimé ;
- buffer de sécurité ;
- pénalités de basis, liquidité et volatilité.

### 5.2 Formule contractuelle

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

### 5.3 Estimation conservatrice du funding

Le funding attendu ne doit pas être un simple `current_funding_rate`.

Recommandation :

```text
conservative_expected_funding_rate =
    min(
        next_predicted_funding_rate,
        rolling_median_funding_rate,
        ewma_funding_rate
    ) * cfg.funding_haircut
```

Pourquoi :

- le funding peut changer ;
- un pic isolé peut disparaître ;
- les papiers sur les perps montrent que coûts et frictions bornent l'arbitrage ;
- les études d'overfit montrent qu'un signal calibré trop fin sur historique peut mentir hors échantillon.

---

## 6) Entry rules v1

Entry autorisée uniquement si toutes les conditions sont vraies :

```text
bot_state == RUNNING
runner_mode in {BACKTEST, LIVE}
execution_mode in {PAPER, LIVE}
market_mode == MARKET_OK
data_integrity == OK
symbol in tradable_universe
spot_symbol.status == TRADING
perp_symbol.status == TRADING
funding_schedule_valid == True
not in funding_event_no_trade_window
expected_net_edge_usd >= min_expected_net_edge_usd
expected_net_edge_bps >= min_expected_net_edge_bps
liquidity_ok == True
spread_ok == True
slippage_estimate_ok == True
margin_buffer_ok == True
no_existing_degraded_state == True
cooldown_active == False
```

V1 recommande :

```text
MARKET_DEFENSIVE => pas de nouvelle entrée
```

Raison :

Le mode défensif est déjà un signal que le marché est moins propre. Avant d'avoir prouvé le sizing réduit en backtest/paper-live, il ne doit pas ouvrir de nouvelle position.

---

## 7) Execution policy v1

### 7.1 Type d'ordre

Recommandation :

```text
LIMIT IOC avec prix agressif borné par slippage cap
```

Pourquoi pas `MARKET` pur :

- marché rapide ;
- impact non borné ;
- backtest plus difficile à rendre réaliste.

Pourquoi pas maker pur en v1 :

- risque de fill partiel ;
- risque de jambe seule ;
- complexité recovery/timeout.

### 7.2 Ouverture

Ordre recommandé :

```text
1. BUY spot
2. Vérifier fill spot
3. SELL/SHORT perp pour le notional exécuté
4. Vérifier hedge drift
```

Raison :

Une jambe `spot_only` temporaire est moins dangereuse qu'une jambe `perp_only`, car elle ne peut pas être liquidée côté futures.

### 7.3 Fermeture

Ordre recommandé :

```text
1. CLOSE perp short
2. Vérifier fill perp
3. SELL spot pour le notional restant
4. Vérifier flat
```

Raison :

La fermeture perp retire d'abord le risque liquidation. Le spot résiduel est directionnel mais non liquidable.

### 7.4 Idempotence

Chaque intention d'ordre doit avoir un `client_order_id` déterministe :

```text
client_order_id = hash(run_id, tick_ts, symbol, leg, action, intent_seq)
```

Règles :

- même intent rejoué après crash ne crée pas de double ordre ;
- ledger écrit `intent -> ack -> fill -> portfolio_update` ;
- recovery compare ledger et broker avant toute nouvelle décision.

Binance supporte `newClientOrderId` côté futures.

---

## 8) Position management

### 8.1 Min-hold économique

Le bot ne doit pas churn pour un micro changement de score.

Sortie volontaire seulement si :

```text
funding_events_since_open >= cfg.min_hold_cycles
```

Exceptions :

- margin guard ;
- liquidation distance trop faible ;
- `MARKET_NO_TRADE` sévère ;
- funding négatif hard ;
- risk_off manuel ;
- kill switch ;
- data hard fail.

### 8.2 Funding négatif après ouverture

Recommandation v1 :

```text
if expected_next_funding_rate <= cfg.funding_negative_hard_threshold:
    CLOSE

elif consecutive_negative_funding_events >= cfg.max_negative_funding_cycles:
    CLOSE

elif expected_net_edge_usd < 0 for cfg.max_negative_edge_cycles:
    CLOSE
```

Pourquoi :

Sortir au premier micro funding négatif peut produire trop de turnover. Mais rester longtemps short perp lorsque les shorts paient les longs détruit l'edge.

### 8.3 Basis guard

Définition :

```text
basis_pct = (perp_mark_price - spot_mid_price) / spot_mid_price
basis_change_since_open_pct = basis_pct - entry_basis_pct
```

Règles :

```text
abs(basis_change_since_open_pct) > cfg.basis_drift_warn_pct
=> reduce ou rebalance

abs(basis_change_since_open_pct) > cfg.basis_drift_hard_pct
=> CLOSE / RISK_OFF selon cfg
```

Raison :

Le trade est delta-neutre approximatif, mais pas sans risque. Le basis peut bouger contre la position et créer du mark-to-market stress, surtout côté marge futures.

---

## 9) Risk model v1

### 9.1 Exposure caps

Règles minimales :

```yaml
max_positions: cfg
max_symbol_notional_usd: cfg
max_total_notional_usd: cfg
max_symbol_equity_pct: cfg
max_total_equity_pct: cfg
max_leverage: cfg
```

V1 recommandé :

```yaml
max_leverage: 1.0 à 2.0
```

### 9.2 Margin policy

Recommandation v1 :

```text
isolated margin par position perp
```

Avantages :

- limite le blast radius par position ;
- facilite l'audit ;
- évite qu'une position contamine tout le wallet futures.

Inconvénient :

- demande un buffer plus strict ;
- nécessite éventuellement un top-up contrôlé ou une fermeture plus rapide.

Règles :

```text
if liquidation_distance_pct < cfg.min_liquidation_distance_pct:
    STOPPING / CLOSE

if maint_margin_ratio > cfg.max_maint_margin_ratio:
    reduce / CLOSE

if futures_available_balance < cfg.min_futures_balance_buffer:
    pause_entries
```

### 9.3 Kill switch

Le kill switch a priorité absolue :

```text
drawdown_daily > cfg.max_daily_dd
or drawdown_global > cfg.max_global_dd
or unreconciled_state_timeout
or critical_exchange_error
=> STOPPING
```

`STOPPING` :

1. cancel open orders ;
2. close perp risk first ;
3. sell spot residual ;
4. write audit log ;
5. STOPPED.

---

## 10) Exit rules v1

Une position peut être fermée par :

| Exit | Déclencheur | Priorité |
|---|---|---:|
| Kill switch | drawdown / état critique | 1 |
| Margin exit | liquidation distance trop faible | 2 |
| Leg mismatch exit | jambe seule / fill inconnu trop longtemps | 3 |
| Data hard fail | funding schedule ou prix invalides | 4 |
| Funding negative hard | funding attendu très négatif | 5 |
| Funding negative persistence | N cycles négatifs | 6 |
| Net edge decay | edge net devenu négatif | 7 |
| Basis hard | basis drift extrême | 8 |
| Market safety | `MARKET_NO_TRADE` sévère | 9 |
| Timeout | max hold dépassé | 10 |
| Manual risk_off | opérateur | selon mode |

Règle :

```text
Les exits de sécurité ignorent min_hold.
Les exits économiques respectent min_hold sauf edge négatif persistant.
```

---

## 11) Universe v1

Un symbole est tradable seulement si :

```text
spot verified_instrument_id status == TRADING
linear perp verified_instrument_id status == TRADING
same base asset
quote/margin/settlement asset compatible, FX observable, règles venue vérifiées
funding history disponible
funding schedule validé
exchange filters chargés
historique minimum disponible
spread <= cfg.max_spread_bps
estimated_slippage <= cfg.max_slippage_bps
volume >= cfg.min_volume_usd
not newly listed unless explicitly allowed
not in delist schedule
```

Recommandation de départ :

```text
Commencer avec les paires BTC et ETH autorisées et liquides (quote selon venue).
Ajouter SOL seulement après validation liquidité, historique et comportement funding.
```

Ne pas démarrer avec des microcaps. Les hauts funding sur microcaps sont souvent compensés par spread, slippage, liquidité, risque de squeeze et risque de delist.

---

## 12) Validation et anti-overfit

### 12.1 Pourquoi c'est obligatoire

Les papiers sur l'overfit de backtest montrent que tester beaucoup de configurations augmente fortement la probabilité de sélectionner une configuration qui semble excellente uniquement par hasard historique.

Conséquence :

```text
La stratégie ne peut pas être validée par un seul backtest flatteur.
```

### 12.2 Protocole minimum

Validation v1 :

```text
1. Calibration locale sur période limitée
2. Walk-forward temporel
3. Test out-of-sample strict
4. Analyse par année
5. Analyse par actif
6. Analyse par régime de volatilité
7. Monte Carlo par trades
8. Monte Carlo par blocs temporels
9. Stress fees/slippage/funding/missing data
10. PASS/FAIL automatique
```

### 12.3 Stress tests obligatoires

```yaml
fees_multiplier: [1.0, 1.25, 1.5]
slippage_multiplier: [1.0, 1.5, 2.0]
funding_haircut: [1.0, 0.75, 0.5]
missed_funding_event: true
funding_flip_after_entry: true
partial_fill_scenarios: true
latency_ms: [0, 500, 2000, 5000]
data_gap_scenarios: true
```

Une config qui échoue un stress de survie sort des candidates prod.

### 12.4 Gates pass/fail recommandés

Exemples de gates à mettre en config :

```yaml
min_positive_years_ratio: 0.70
max_daily_drawdown_pct: cfg
max_global_drawdown_pct: cfg
max_turnover_monthly: cfg
min_profit_factor: cfg
max_single_symbol_pnl_share: cfg
max_worst_year_loss_pct: cfg
max_mc_p05_drawdown_pct: cfg
min_mc_p05_final_pnl_usd: cfg
```

Les valeurs exactes doivent être choisies après premiers backtests exploratoires, mais les gates eux-mêmes doivent être obligatoires.

---

## 13) Config minimale à ajouter

```yaml
strategy:
  version: "cash_carry_spot_perp_v1"
  exchange_scope: "same_venue_multi_adapter"
  spot_connector: "<configured_spot_adapter>"
  perp_connector: "<configured_linear_perp_adapter>"
  allowed_construction: "long_spot_short_perp"
  hedge_ratio_target: 1.0
  hedge_metric: base_units  # proposition à valider
  expected_holding_events: null  # à calibrer
  max_hedge_drift_warn_pct: null  # migration unités, à calibrer
  max_hedge_drift_hard_pct: null  # migration unités, à calibrer

funding:
  require_positive_expected_funding: true
  funding_haircut: 0.75
  min_expected_net_edge_usd: null
  min_expected_net_edge_bps: null
  funding_negative_hard_threshold: null
  max_negative_funding_cycles: 2
  max_negative_edge_cycles: 2
  funding_event_no_trade_before_sec: 120
  funding_event_no_trade_after_sec: 120
  min_entry_lead_time_before_funding_sec: 300

execution:
  order_policy: "limit_ioc_with_slippage_cap"
  open_sequence: ["spot_buy", "perp_short"]
  close_sequence: ["perp_close", "spot_sell"]
  max_leg_mismatch_duration_sec: 10
  max_unknown_order_state_sec: 10
  deterministic_client_order_id: true

risk:
  margin_mode: "isolated"
  max_leverage: 2.0
  min_liquidation_distance_pct: null
  max_positions: null
  max_symbol_notional_usd: null
  max_total_notional_usd: null
  max_symbol_equity_pct: null
  max_total_equity_pct: null

universe:
  require_spot_and_perp: true
  min_history_days: null
  max_spread_bps: null
  max_slippage_bps: null
  min_volume_usd: null
  allow_new_listings: false
```

Les `null` sont intentionnels : ils doivent être décidés ou calibrés, jamais remplacés par un fallback silencieux.

---

## 14) Matrice de véracité

| Affirmation | Véracité | Source | Impact produit |
|---|---|---|---|
| Funding positif : longs paient shorts | Forte, officielle | Binance Academy, Bybit, OKX | Justifie long spot + short perp |
| Funding négatif : shorts paient longs | Forte, officielle | Binance Academy, Bybit, OKX | Déclenche sortie ou no-trade |
| Funding fee = notional * funding rate | Forte, officielle | Bybit, OKX ; Binance funding history fournit rate/time/mark | Formule PnL funding |
| Les schedules peuvent varier | Forte, officielle | Binance `fundingInfo`, Bybit, OKX | Pas de hardcode 8h |
| Les ordres doivent respecter tick/step/min notional | Forte, officielle | Binance exchange filters | Prévalidation obligatoire |
| Fees maker/taker doivent être intégrés | Forte, officielle | Binance `commissionRate` | Edge net, pas gross |
| Le risk futures doit surveiller liquidation/margin | Forte, officielle | Binance `positionRisk`, `leverageBracket` | Margin guard obligatoire |
| Les perps ne convergent pas mécaniquement comme futures expirants | Forte, recherche | He, Manela, Ross, von Wachter | Basis risk obligatoire |
| Le funding arbitrage peut être rentable mais dépend des coûts/frictions | Moyenne à forte, recherche | Werapun et al. 2025 ; littérature perp | Stress costs obligatoire |
| Tester trop de configs crée de l'overfit | Forte, recherche | Bailey, Borwein, López de Prado, Zhu | Walk-forward + pass/fail |
| Acheter spot avant short perp est plus sûr | Recommandation d'ingénierie | Déduit du risque liquidation | Intégré SPEC v1, à surveiller paper-live |
| Limit IOC avec slippage cap est préférable au market pur | Recommandation d'ingénierie | Déduit des contraintes d'exécution | Intégré SPEC v1, à stress-tester |
| `MARKET_DEFENSIVE` ne doit pas ouvrir en v1 | Recommandation prudente | Cohérent risk-first | Intégré SPEC v1, révisable après preuves |

---

## 15) Sources

### Sources officielles

- Binance Academy — What Are Funding Rates in Crypto Markets?
  https://www.binance.com/en/academy/articles/what-are-funding-rates-in-crypto-markets

- Binance USDⓈ-M Futures API — Get Funding Rate History
  https://developers.binance.com/docs/derivatives/usds-margined-futures/market-data/rest-api/Get-Funding-Rate-History

- Binance USDⓈ-M Futures API — Get Funding Info
  https://developers.binance.com/docs/derivatives/usds-margined-futures/market-data/rest-api/Get-Funding-Rate-Info

- Binance USDⓈ-M Futures API — Exchange Information
  https://developers.binance.com/docs/derivatives/usds-margined-futures/market-data/rest-api/Exchange-Information

- Binance Spot API — Filters
  https://developers.binance.com/docs/binance-spot-api-docs/filters

- Binance USDⓈ-M Futures API — User Commission Rate
  https://developers.binance.com/docs/derivatives/usds-margined-futures/account/rest-api/User-Commission-Rate

- Binance USDⓈ-M Futures API — Notional and Leverage Brackets
  https://developers.binance.com/docs/derivatives/usds-margined-futures/account/rest-api/Notional-and-Leverage-Brackets

- Binance USDⓈ-M Futures API — Position Information V3
  https://developers.binance.com/docs/derivatives/usds-margined-futures/trade/rest-api/Position-Information-V3

- Binance USDⓈ-M Futures API — New Order
  https://developers.binance.com/docs/derivatives/usds-margined-futures/trade/rest-api/New-Order

- Binance Public Data
  https://github.com/binance/binance-public-data/

- Bybit Help Center — Funding Fee Calculation
  https://www.bybit.com/en/help-center/article/Funding-fee-calculation

- OKX Help — Perpetual Funding Fee Mechanism
  https://www.okx.com/en-us/help/perps-funding-fee-mechanism

### Recherche / finance

- He, Manela, Ross, von Wachter — Fundamentals of Perpetual Futures
  https://arxiv.org/abs/2212.06888

- Werapun et al. — Exploring Risk and Return Profiles of Funding Rate Arbitrage on CEX and DEX
  https://www.sciencedirect.com/science/article/pii/S2096720925000818

- Bailey, Borwein, López de Prado, Zhu — Pseudo-Mathematics and Financial Charlatanism: The Effects of Backtest Overfitting on Out-of-Sample Performance
  https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2308659

- López de Prado — Advances in Financial Machine Learning, Wiley, 2018
  https://www.oreilly.com/library/view/advances-in-financial/9781119482086/

### Implémentation open source à utiliser comme inspiration, pas comme vérité

- Hummingbot — Spot Perpetual Arbitrage
  https://hummingbot.org/strategies/v1-strategies/spot-perpetual-arbitrage/

---

## 16) Points à valider ensemble

1. Définir les premiers seuils non calibrés :
   - `min_expected_net_edge_bps`
   - `min_liquidation_distance_pct`
   - `max_hedge_drift_warn_pct`
   - `max_hedge_drift_hard_pct`
   - `max_spread_bps`
   - `max_slippage_bps`
2. Valider l'univers initial : BTC/ETH seulement, ou BTC/ETH/SOL.
3. Valider `isolated margin` plutôt que cross margin avant live.
4. Calibrer le protocole no-trade autour funding event.
5. Définir les gates pass/fail chiffrés après premiers backtests exploratoires.


## 17) Clarifications économiques à valider avant implémentation

- Une position V1 reste sur une seule venue. Le compte spot et le compte dérivés doivent être compatibles et autorisés ; aucun transfert automatique cross-venue. Capital et marge ne sont jamais fongibles implicitement. V2 comparaison globale read-only ; V3 cross-venue/perp-perp hors scope.
- Le signe normalisé du taux est positif quand longs paient shorts ; paiement réalisé signé en devise de règlement et converti au FX point-in-time ; pas de double règlement. L'observation indicative, le schedule et le settlement sont distincts.
- Pour des contrats linéaires, notional hedge et delta hedge divergent si le basis diffère. Exemple spot 100, perp 105, notionnels 10 000 : long 100 unités, short 95,238095 unités, delta résiduel 4,761905. La couverture candidate se mesure en unités base corrigées du multiplicateur ; la marge et le basis restent surveillés séparément. Ne pas réutiliser les anciens seuils sans vérifier unités et %. Contrats inverses/quanto hors V1.
- Horizon H explicite : somme des paiements conservateurs attendus durant H contre frais/slippage round-trip, buffer et pénalités ; prochain règlement != horizon total. Ne pas interpréter ce score comme PnL réalisé ; coût du capital et FX explicites. Min-hold économique cohérent avec horizon, pas d'obligation de conserver une exposition dangereuse ; revoir double comptage éventuel des coûts.
- Lifecycle guard : bloquer nouvelles entrées si statut, calendrier, droits ou metadata critiques inconnus ; retrait annoncé implique analyse de sortie sécurisée, preuve et ReasonCode, pas d'ordre aveugle déclenché par un titre. Crowding factors Godzilla : seulement candidats après ablation.


## 18) Raccord aux contrats de modules

[MODULE_INDEX](specs/MODULE_INDEX.md) rend explicites les modules FundingEngine (horizon et règlement), FeeEngine (coûts exacts), HedgeEngine (convention base units à valider), CollateralEngine/MarginAndLiquidationEngine (collatéral et calculs de marge par profil), CounterpartyRiskEngine (caps par entité), LiquidityEngine (capacité), CrowdingEngine (shadow puis promotion), InstrumentLifecycleEngine (garde obligatoire). Les contraintes de taille et les permissions sont cumulatives ; aucun score ne contourne les hard gates. Le V1 reste same-venue ; aucune venue réelle, formule externe ou politique crowding n'est déclarée validée. Les thresholds et conventions ouverts du §17 restent à approuver avant code.
