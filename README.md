# Funding Bot

> **Direction produit (10 décembre 2026)** — V1 multi-exchange indépendante, positions cash & carry same-venue. Pas de dépendance Binance ni d'exchange live présélectionné. [Contrat adaptateurs](docs/EXCHANGE_ADAPTER_CONTRACT.md) · [Audit bibliothèques et protocole de validation](docs/RESEARCH_INTEGRATION_AUDIT.md). Dépôt documentaire : les fonctionnalités décrites sont des cibles, pas un bot opérationnel.

<p align="center">
  <img alt="Funding Bot animated banner" src="assets/funding-bot-banner.svg" width="100%">
</p>

<p align="center">
  <img alt="Python 3.11+ animated logo" src="assets/logo-python-animated.svg" height="28">
  <img alt="Tick driven engine animated logo" src="assets/logo-engine-animated.svg" height="28">
  <img alt="Backtest replay animated logo" src="assets/logo-backtest-animated.svg" height="28">
  <img alt="Paper live animated logo" src="assets/logo-paper-animated.svg" height="28">
  <img alt="Live broker animated logo" src="assets/logo-live-animated.svg" height="28">
  <img alt="SPEC first animated logo" src="assets/logo-spec-animated.svg" height="28">
</p>

**Moteur cash & carry deterministe pour backtester, simuler en paper-live et executer une strategie de funding avec audit complet.**

---

Funding Bot est concu comme un moteur de decision vendable, reproductible et audit-ready. Le projet vise une strategie de carry / cash & carry sur contrats perpetuals, avec une contrainte centrale : **backtest, paper-live et live doivent partager exactement le meme pipeline metier**.

La strategie v1 est maintenant figée côté contrat produit :

```text
Long spot + short perpetual linéaire sur la même venue éligible
```

Le bot ne cherche pas a predire le prix. Il cherche a capter un funding positif net, uniquement si les couts, le slippage, le basis, la liquidite et le risque de marge laissent un edge conservateur.

Seules trois implementations peuvent changer selon le mode :

| Couche | Backtest | Paper-live | Live |
|---|---:|---:|---:|
| Clock | historique | temps reel | temps reel |
| DataSource | dataset local | donnees marche | donnees marche |
| Broker | simule | simule | reel |

Tout le reste reste commun : features, scores, market filter, risk, decision, ledger, portfolio, observability et replay.

## Documents Canonique

| Document | Role |
|---|---|
| [`docs/EXCHANGE_ADAPTER_CONTRACT.md`](docs/EXCHANGE_ADAPTER_CONTRACT.md) | Contrats venue/compte/instrument, éligibilité, données, funding, exécution et gates. |
| [`docs/RESEARCH_INTEGRATION_AUDIT.md`](docs/RESEARCH_INTEGRATION_AUDIT.md) | Décisions KEEP/SKIP, fonctions externes, destinations, limites et benchmarks à exécuter. |
| [`SPEC.md`](SPEC.md) | Source de verite produit : invariants, contrats, logique de risque, observabilite, packaging client et regles de validation. |
| [`ROADMAP.md`](ROADMAP.md) | Ordre d'execution : phases, livrables, workflow Git, definition of done et discipline de merge. |
| [`docs/STRATEGY_CONTRACT_V1.md`](docs/STRATEGY_CONTRACT_V1.md) | Tracabilite des sources et recommandations ayant servi a figer le contrat cash & carry v1. |
| [`docs/DEPLOYMENT_CONTRACT.md`](docs/DEPLOYMENT_CONTRACT.md) | Contrat de deploiement : Docker, licence, paiement, CI, security gates, Supabase, monitoring, backups et rollback. |
| [`docs/IP_PROTECTION_CONTRACT.md`](docs/IP_PROTECTION_CONTRACT.md) | Contrat anti-copie / anti-reverse : source absent, coeur compile, watermark, licence online et revocation. |
| [`docs/VISION.md`](docs/VISION.md) | Vision produit et doctrine harmonisees avec le contrat v1. |
| [`docs/FEATURES.md`](docs/FEATURES.md) | Inventaire fonctionnel par couches, incluant les features strategy v1. |

> Toute modification de comportement, d'interface ou de convention doit d'abord etre ecrite dans `SPEC.md`, puis seulement implementee.

## Doctrine

| Principe | Definition |
|---|---|
| **Pipeline unique** | Un seul moteur, enrichi couche par couche. Pas de logique metier divergente entre backtest, paper-live et live. |
| **Tick-driven** | Toute decision est declenchee par un tick explicite et timestamped. Aucune decision implicite entre deux etats. |
| **No lookahead** | A `ts`, le moteur ne lit jamais de donnees futures. Les caches et features restent strictement bornes par le temps. |
| **Cfg-only** | Aucun seuil cache dans le code metier. Les parametres viennent de la configuration et sont valides. |
| **ReasonCodes stables** | Chaque `HOLD`, `SKIP`, entree, sortie ou kill switch doit etre explicable par un code stable. |
| **Survie avant PnL** | Le produit optimise d'abord la robustesse, l'exposition, l'auditabilite et la capturabilite du funding. |
| **Strategy v1 stricte** | Long spot + short perp uniquement, pas de funding negatif, pas de jambe seule volontaire. |

## Pipeline Cible

```mermaid
flowchart LR
    A["Clock"] --> B["DataSource"]
    B --> C["Features"]
    C --> D["Scores"]
    D --> E["Market Filter"]
    E --> F["Risk"]
    F --> G["Decision"]
    G --> H["Broker"]
    G --> I["Ledger"]
    I --> J["Portfolio"]
    G --> K["JSONL Logs"]
    K --> L["Replay / Audit"]

    classDef core fill:#0f172a,stroke:#14b8a6,color:#f8fafc;
    classDef risk fill:#1f2937,stroke:#f59e0b,color:#f8fafc;
    classDef audit fill:#111827,stroke:#22c55e,color:#f8fafc;

    class A,B,C,D,E,G,H,I,J core;
    class F risk;
    class K,L audit;
```

## Ce Que Le Produit Doit Prouver

| Question | Reponse attendue |
|---|---|
| Pourquoi le bot a agi ? | ReasonCode stable, timestamp precis, features et scores associes. |
| Quelles donnees etaient visibles ? | Donnees disponibles a `ts`, jamais apres `ts`. |
| Le live est-il coherent avec le backtest ? | Meme pipeline decisionnel, seules les couches clock/data/broker changent. |
| Peut-on rejouer un incident ? | Logs JSONL stricts, 1 ligne par tick, replay deterministe du moteur. |
| Peut-on vendre le produit ? | Packaging Docker / tar.zst, source sensible absent, coeur compile, watermark, licence, revocation, paiement, CI/security gates, monitoring et rollback. |

## Structure Cible

```text
Funding/
├── SPEC.md
├── ROADMAP.md
├── README.md
├── .gitignore
├── .env.example
├── docs/
│   ├── STRATEGY_CONTRACT_V1.md
│   ├── DEPLOYMENT_CONTRACT.md
│   ├── IP_PROTECTION_CONTRACT.md
│   ├── VISION.md
│   └── FEATURES.md
├── pyproject.toml
├── funding_bot_cli.py
├── funding_bot/
│   ├── config/
│   ├── domain/
│   ├── data/
│   ├── features/
│   ├── scores/
│   ├── strategy/
│   ├── risk/
│   ├── execution/
│   ├── runners/
│   ├── observability/
│   └── state/
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── runs/
│   ├── backtests/
│   ├── reports/
│   ├── logs/
│   └── control/
├── docker/
└── infra/
```

## Roadmap Courte

| Phase | Objectif | Definition of Done |
|---|---|---|
| **-1** | Structure repo, workflow Git, discipline de merge | `main` stable, branches conventionnees, structure figee, merge rule acceptee. |
| **0** | Skeleton + vertical slice | Premier pipeline end-to-end executable et teste. |
| **1** | Market safety verrouillee | Funding schedule, cfg-only, rule of gold, logs/replay stables. |
| **2** | Execution + ledger | Paper broker, idempotence, recovery, kill switch, detection multi-leg. |
| **3** | Strategy v1 paper | Long spot + short perp, edge net, exits, hedge/basis/margin guards. |
| **4+** | Calibration, validation, live, deploy | Walk-forward, Monte Carlo, paper-live, CI/security gates, staging/prod, monitoring, backups et rollback. |

## Workflow Git

`main` represente la version stable, demonstrable et vendable. Aucun commit metier experimental ne doit y arriver directement.

```text
main                  version stable
develop               integration intermediaire
feature/<nom>         nouvelle fonctionnalite complete
fix/<nom>             correction ciblee
experiment/<nom>      exploration non mergee directement
```

Avant merge vers `main`, une feature doit avoir ete testee :

1. en isolement,
2. comme feature complete,
3. end-to-end avec le bot complet.

## Statut

Le repository est actuellement en **Phase -1** : specification, structure et discipline de travail. Aucune logique metier ne doit etre ajoutee tant que la base repo n'est pas propre, controlee et reversible.

---

*Projet construit autour d'une idee simple : si une decision ne peut pas etre rejouee, expliquee et auditee, elle ne doit pas piloter de capital.*


## Contrats de modules

[Module index — 15 spécifications individuelles](docs/specs/MODULE_INDEX.md) : responsabilités, entrées/sorties, formules, invariants, scénarios d'échec, métriques, tests identifiés et gates de maturité. Documentation cible ; aucune implémentation ou venue live validée. Les choix externes sont expliqués dans [l'audit](docs/RESEARCH_INTEGRATION_AUDIT.md).
