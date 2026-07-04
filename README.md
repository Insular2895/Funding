# Funding Arbitrage Engine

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

Le produit est un **Single Exchange Spot/Perpetual Funding Arbitrage Engine**,
vendable, reproductible et audit-ready. Le repository repart d'une feuille blanche :
il ne corrige pas l'ancien bot. Backtest, paper-live et live doivent partager
exactement le meme pipeline metier.

La strategie v1 est maintenant figée côté contrat produit :

```text
selected venue spot long + same-venue linear perpetual short
```

Le moteur ne connait aucun exchange. Un `VenueAdapter` lui fournit des donnees et
regles normalisees. Il cherche un funding positif net uniquement si fees,
slippage, basis, funding-flip, liquidite, volatilite et safety buffer laissent un
edge conservateur. Binance est un premier adapter de recherche/replay/paper, pas
une cible live francaise presumee.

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
| [`SPEC.md`](SPEC.md) | Source de verite produit : invariants, contrats, logique de risque, observabilite, packaging client et regles de validation. |
| [`ROADMAP.md`](ROADMAP.md) | Ordre d'execution : phases, livrables, workflow Git, definition of done et discipline de merge. |
| [`docs/STRATEGY_CONTRACT_V1.md`](docs/STRATEGY_CONTRACT_V1.md) | Tracabilite des sources et recommandations ayant servi a figer le contrat cash & carry v1. |
| [`docs/DEPLOYMENT_CONTRACT.md`](docs/DEPLOYMENT_CONTRACT.md) | Contrat de deploiement : Docker, licence, paiement, CI, security gates, Supabase, monitoring, backups et rollback. |
| [`docs/IP_PROTECTION_CONTRACT.md`](docs/IP_PROTECTION_CONTRACT.md) | Contrat anti-copie / anti-reverse : source absent, coeur compile, watermark, licence online et revocation. |
| [`docs/VISION.md`](docs/VISION.md) | Vision produit et doctrine harmonisees avec le contrat v1. |
| [`docs/FEATURES.md`](docs/FEATURES.md) | Inventaire fonctionnel par couches, incluant les features strategy v1. |
| [`docs/RESEARCH_BEFORE_CODE.md`](docs/RESEARCH_BEFORE_CODE.md) | Gate obligatoire pour sourcer, challenger et valider une proposition avant de coder. |
| [`docs/RESEARCH_SOURCE_MAP.md`](docs/RESEARCH_SOURCE_MAP.md) | Carte d'activation des sources par question de recherche et d'implementation. |
| [`docs/RESEARCH_PLAN.md`](docs/RESEARCH_PLAN.md) | Programme R1-R5 et livrables de recherche avant Phase 0. |
| [`docs/RESEARCH_LIBRARY.md`](docs/RESEARCH_LIBRARY.md) | Bibliotheque officielle et workflow PDF vers Markdown vers fiches. |
| [`docs/DATA_CONTRACT.md`](docs/DATA_CONTRACT.md) | Contrats normalises et frontiere `VenueAdapter`. |
| [`docs/VALIDATION_CONTRACT.md`](docs/VALIDATION_CONTRACT.md) | Validation scientifique, paper certification et gates live. |
| [`docs/PHASE_0_READINESS.md`](docs/PHASE_0_READINESS.md) | Checklist bloquante avant le premier skeleton. |
| [`docs/research/venues/`](docs/research/venues/) | Fiches officielles et limites par venue. |
| [`docs/FUTURE_PRODUCT_CANDIDATES.md`](docs/FUTURE_PRODUCT_CANDIDATES.md) | Deux pistes produit futures conservees hors scope et en attente de validation. |

> Toute modification de comportement, d'interface ou de convention doit d'abord etre ecrite dans `SPEC.md`, puis seulement implementee.
>
> Toute proposition de modification doit aussi franchir le gate
> [`Research Before Code`](docs/RESEARCH_BEFORE_CODE.md) : les sources sont consultees,
> les hypotheses et risques sont explicites, puis le contrat est valide avant le code.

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
| **Venue-neutral** | La strategie ne connait aucune venue ; capacites et regles restent dans l'adapter. |
| **Research first** | Une ressource pertinente est analysee et reliee avant le code qui en depend. |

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
│   ├── FEATURES.md
│   ├── RESEARCH_PLAN.md
│   ├── RESEARCH_LIBRARY.md
│   ├── DATA_CONTRACT.md
│   ├── VALIDATION_CONTRACT.md
│   └── research/venues/
├── pyproject.toml
├── funding_engine_cli.py
├── funding_engine/
│   ├── config/
│   ├── domain/
│   ├── ports/
│   ├── adapters/
│   ├── strategy/
│   ├── risk/
│   ├── execution/
│   ├── reconciliation/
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
| **-1** | Recherche, contrats, structure et gouvernance | R1-R5 documentes, venues cartographiees, contrats data/validation coherents, checklist Phase 0 acceptee. |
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

Le repository est actuellement en **Phase -1**. Aucune logique metier ne doit etre
ajoutee avant validation explicite des recherches R1-R5, des contrats, de la
coherence documentaire et de la checklist de preparation Phase 0.

---

*Projet construit autour d'une idee simple : si une decision ne peut pas etre rejouee, expliquee et auditee, elle ne doit pas piloter de capital.*
