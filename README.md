<div align="center">

  <img src="https://capsule-render.vercel.app/api?type=waving&height=220&color=0:101820,45:0B7285,100:2F9E44&text=Funding%20Bot&fontColor=FFFFFF&fontAlign=50&fontAlignY=38&desc=Cash%20%26%20Carry%20engine%20with%20deterministic%20risk%20control&descAlign=50&descAlignY=58&animation=fadeIn" alt="Funding Bot banner" width="100%" />

  <a href="https://github.com/Insular2895/Funding">
    <img src="https://readme-typing-svg.demolab.com?font=Inter&weight=700&size=22&duration=2400&pause=700&color=0B7285&center=true&vCenter=true&width=760&lines=Backtest+%E2%86%92+Paper+%E2%86%92+Live;Un+pipeline.+Les+memes+decisions.;Deterministe.+Auditable.+Vendable." alt="Animated project statement" />
  </a>

  <p>
    <img src="https://img.shields.io/badge/status-specification%20first-0B7285?style=for-the-badge" alt="Project status" />
    <img src="https://img.shields.io/badge/pipeline-backtest%20%7C%20paper%20%7C%20live-2F9E44?style=for-the-badge" alt="Pipeline" />
    <img src="https://img.shields.io/badge/engine-tick--driven-101820?style=for-the-badge" alt="Tick-driven engine" />
    <img src="https://img.shields.io/badge/risk-kill%20switch-C92A2A?style=for-the-badge" alt="Risk controls" />
  </p>

  <p>
    <a href="./SPEC.md"><img src="https://img.shields.io/badge/read-SPEC.md-0B7285?style=flat-square" alt="Read SPEC.md" /></a>
    <a href="./ROADMAP.md"><img src="https://img.shields.io/badge/read-ROADMAP.md-2F9E44?style=flat-square" alt="Read ROADMAP.md" /></a>
    <img src="https://img.shields.io/badge/mode-deterministic-101820?style=flat-square" alt="Deterministic mode" />
    <img src="https://img.shields.io/badge/lookahead-forbidden-C92A2A?style=flat-square" alt="No lookahead" />
  </p>

</div>

---

## Vision

Funding Bot est un moteur de trading cash & carry concu pour valider, executer et auditer des strategies de funding sur trois modes d'execution :

- **Backtest** : validation historique sur datasets controles.
- **Paper-live** : donnees reelles, execution simulee.
- **Live** : execution reelle avec le meme pipeline de decision.

Le projet repose sur une contrainte produit centrale : **le moteur de decision doit rester identique en backtest, paper-live et live**. Seules les implementations de la clock, de la source de donnees et du broker peuvent differer.

## Source De Verite

Ce repository est specification-first. Les documents ci-dessous definissent le produit et l'ordre d'execution :

| Document | Role |
| --- | --- |
| [`SPEC.md`](./SPEC.md) | Contrat produit canonique : invariants, regles de pipeline, doctrine de configuration, modele de risque, observabilite et contraintes de deploiement client. |
| [`ROADMAP.md`](./ROADMAP.md) | Plan d'execution : discipline repo, ordre des phases, livrables et definition of done. |

Toute modification de comportement, d'interface, de convention ou de contrat doit etre ecrite dans `SPEC.md` avant implementation.

## Non Negociables

| Regle | Sens |
| --- | --- |
| **Pipeline unique** | Backtest, paper-live et live partagent les memes modules metier. |
| **Moteur tick-driven** | Chaque decision est declenchee par un tick explicite et timestamped. |
| **No lookahead** | Une decision a `ts` ne lit que les donnees disponibles a `ts` ou avant. |
| **Cfg-only** | Aucun defaut cache dans la logique metier. Une config manquante doit echouer a la validation. |
| **Decisions auditables** | Chaque `HOLD`, `SKIP`, entree, sortie et action de risque doit etre loguee avec des reason codes stables. |
| **Risque avant performance** | Survie, kill switches et controle d'exposition passent avant l'optimisation du PnL. |

## Architecture Cible

```text
project-root/
├─ SPEC.md
├─ ROADMAP.md
├─ README.md
├─ pyproject.toml
├─ funding_bot_cli.py
├─ funding_bot/
│  ├─ config/
│  ├─ domain/
│  ├─ data/
│  ├─ features/
│  ├─ scores/
│  ├─ strategy/
│  ├─ risk/
│  ├─ execution/
│  ├─ runners/
│  ├─ observability/
│  └─ state/
├─ tests/
│  ├─ unit/
│  ├─ integration/
│  └─ e2e/
├─ runs/
│  ├─ backtests/
│  ├─ reports/
│  ├─ logs/
│  └─ control/
├─ docker/
└─ infra/
```

## Phases D'Execution

| Phase | Focus | Sortie attendue |
| --- | --- | --- |
| **-1** | Discipline repository | `main` stable, regles de branches, regles de merge, structure repo figee. |
| **0** | Skeleton + vertical slice | Pipeline minimal end-to-end executable et testable. |
| **1+** | Modules incrementaux | Chaque feature arrive sous forme de vertical slice testee. |
| **4/5** | Campagnes de backtest et validation | Le scope dataset doit etre explicitement valide avant tout lancement. |

## Doctrine Operationnelle

Le bot doit etre explicable apres coup. Les logs ne sont pas decoratifs : ils font partie du produit.

Chaque decision doit permettre de comprendre :

- quelles donnees etaient disponibles,
- quelles features et quels scores ont ete calcules,
- quelles contraintes de risque se sont appliquees,
- quel reason code a ete emis,
- si le moteur a tenu, ignore, entre, sorti ou stoppe.

## Git Discipline

`main` est la branche stable et demonstrable. Le travail de feature doit se faire sur des branches dediees :

```text
feature/<name>
fix/<name>
experiment/<name>
```

Avant merge vers `main`, une feature doit passer :

1. des tests isoles,
2. des tests de feature complete,
3. des tests end-to-end du bot.

## Statut Actuel

Le repository est actuellement en phase de specification et de structure. L'implementation commence uniquement apres validation de la Phase `-1`.

---

<div align="center">

  <sub>Construit pour la recherche deterministe, l'execution controlee et l'auditabilite client-grade.</sub>

</div>
