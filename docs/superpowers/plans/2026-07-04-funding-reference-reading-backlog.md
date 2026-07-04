# Funding Reference Reading Backlog Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add the user-provided books and technical references as a provenance-tracked, module-activated research backlog that must be reviewed before relevant Funding Bot code is written.

**Architecture:** The repository receives one normalized reading backlog, while `RESEARCH_SOURCE_MAP.md` remains the routing entrypoint and `AGENTS.md` enforces activation before code. The Graphipy Funding project receives a short source note and index links, without treating the bibliography as validated evidence.

**Tech Stack:** Markdown, YAML-style metadata, Git, GitHub draft PR, Graphipy project Markdown.

---

### Task 1: Add the normalized repository reading backlog

**Files:**
- Create: `docs/REFERENCE_READING_BACKLOG.md`

- [ ] **Step 1: Create provenance and governance metadata**

Add:

```markdown
---
status: source_leads_not_individually_validated
source_class: user_source
received: 2026-07-04
source_sha256: 9e444accbdbc2a70069d2e956760e5d1053f24e497cebd219ca8e756335a0143
freshness_status: date_unverified
---
```

State explicitly that:

- every title is a `discovery_lead` until identity, edition, date, method, and applicability are checked;
- `older_than_5y` is a review trigger rather than a rejection;
- official current documentation overrides books for APIs, fees, margin, product availability, and regulation;
- only module-relevant references are blocking before that module is coded.

- [ ] **Step 2: Add the core Strategy v1 reading route**

Create a `Core Strategy v1` table with:

| Module | References to activate |
|---|---|
| Funding, futures, basis | A Complete Guide to the Futures Market; Advanced Futures Trading Strategies; Systematic Trading; Options, Futures, and Other Derivatives; Perpetual Futures Pricing; Funding Rate Mechanism in Perpetual Futures; Crypto Carry |
| Microstructure and execution | Trading and Exchanges; Market Microstructure Theory; Algorithmic and High-Frequency Trading |
| Backtesting and falsification | Advances in Financial Machine Learning; Evidence-Based Technical Analysis; Building Winning Algorithmic Trading Systems; Testing and Tuning Market Trading Systems; Permutation and Randomization Tests; The Evaluation and Optimization of Trading Strategies; Quantitative Trading |
| Statistics and simulation | All of Statistics; Statistical Inference; Monte Carlo Methods in Financial Engineering; The Improbability Principle |
| Risk | Quantitative Risk Management; Value at Risk; The Essentials of Risk Management; The Failure of Risk Management |
| Architecture and operations | Designing Data-Intensive Applications; Clean Architecture; Refactoring; Domain-Driven Design; Release It!; Site Reliability Engineering; Effective Python |

- [ ] **Step 3: Add the complete categorized backlog**

Preserve these additional references as module-activated leads:

```text
Algorithmic Trading — Ernest Chan
Python for Algorithmic Trading — Yves Hilpisch
Machine Learning for Algorithmic Trading — Stefan Jansen
Trading Systems and Methods — Perry Kaufman
The Elements of Quantitative Investing — Giuseppe A. Paleologo
Statistical Arbitrage — Andrew Pole
The Improbability Principle — David J. Hand
All of Statistics — Larry Wasserman
Statistical Inference — Casella and Berger
Machine Learning for Asset Managers — Marcos López de Prado
Evidence-Based Technical Analysis — David Aronson
Financial Risk Management for Dummies — Aaron Brown
Value at Risk — Philippe Jorion
Quantitative Risk Management — McNeil, Frey, and Embrechts
Active Portfolio Management — Grinold and Kahn
Adaptive Markets — Andrew Lo
Elements of Information Theory — Cover and Thomas
selected information-theory papers — Claude Shannon
The Craft of Research — Booth and collaborators
Research Methods for Business Students — Saunders and collaborators
Convex Optimization — Boyd and Vandenberghe
Numerical Optimization — Nocedal and Wright
Time Series Analysis — James Hamilton
Forecasting: Principles and Practice — Hyndman and Athanasopoulos
Hands-On Machine Learning — Aurélien Géron
Pattern Recognition and Machine Learning — Christopher Bishop
High-Frequency Trading — Irene Aldridge
Option Volatility and Pricing — Sheldon Natenberg
Volatility Trading — Euan Sinclair
Positional Option Trading — Euan Sinclair
Dynamic Hedging — Nassim Nicholas Taleb
FX Options and Structured Products — Uwe Wystup
Probability Theory: The Logic of Science — E. T. Jaynes
Against the Gods — Peter Bernstein
Python for Finance — Yves Hilpisch
Fluent Python — Luciano Ramalho
C++ Software Design — Klaus Iglberger
Effective Modern C++ — Scott Meyers
Operating Systems: Three Easy Pieces
```

Add separate `current documentation`, `institutional/practitioner leads`, `data
vendors`, and `open-source implementation references` sections for:

```text
Paradigm
Wintermute Research
Jane Street Tech Blog
Citadel Securities
Hudson River Trading
Two Sigma
CCXT
Binance
Bybit
OKX
Deribit
Hyperliquid
Docker
PostgreSQL
Redis
Prometheus
Grafana
GitHub Actions
FastAPI
Coinalyze
Coinglass
Laevitas
Kaiko
Amberdata
CryptoQuant
Glassnode
Freqtrade
Backtrader
VectorBT
Zipline Reloaded
Qlib
OpenBB
hftbacktest
gs-quant
QuantConnect Lean
```

- [ ] **Step 4: Add activation and completion rules**

Require each activated reference to record:

```text
identity_status
edition_or_version
publication_or_revision_date
age_bucket
chapters_or_sections_reviewed
claims_used
contradicting_evidence
implementation_impact
validation_status
```

A module may pass the reading gate when its research note covers the relevant
mechanisms and risks. Reading every book cover-to-cover is not required.

- [ ] **Step 5: Verify the backlog**

Run:

```bash
rg -n "source_sha256|older_than_5y|Core Strategy v1|identity_status|Quantitative Risk Management|Designing Data-Intensive Applications" docs/REFERENCE_READING_BACKLOG.md
```

Expected: all required governance fields and representative references are found.

### Task 2: Route agents through the backlog

**Files:**
- Modify: `AGENTS.md`
- Modify: `docs/RESEARCH_SOURCE_MAP.md`

- [ ] **Step 1: Update the mandatory reading order**

In `AGENTS.md`, require agents to read:

```text
docs/REFERENCE_READING_BACKLOG.md
```

after `docs/RESEARCH_SOURCE_MAP.md`, but activate only the sections relevant to the
module being changed.

- [ ] **Step 2: Add the backlog to the research gate**

Require the development note or PR to record:

- backlog sections activated;
- references actually reviewed;
- five-year age classification;
- why older sources remain applicable;
- current official sources used to refresh changeable facts.

- [ ] **Step 3: Update the source activation map**

Add links from each existing question family in `docs/RESEARCH_SOURCE_MAP.md` to
the matching backlog section. Add a dedicated `Reference reading backlog` section
that records the user-source hash and the `source_leads_not_individually_validated`
status.

- [ ] **Step 4: Verify routing**

Run:

```bash
rg -n "REFERENCE_READING_BACKLOG|five-year|older sources|backlog sections" AGENTS.md docs/RESEARCH_SOURCE_MAP.md
```

Expected: both entrypoint files route relevant coding work through the backlog.

### Task 3: Link the new source to the approved design

**Files:**
- Modify: `docs/superpowers/specs/2026-07-04-research-first-multi-venue-paper-design.md`

- [ ] **Step 1: Add the book-list provenance**

Add the filename, reception date, SHA-256, `user_source`, and
`source_leads_not_individually_validated` status to the provenance section.

- [ ] **Step 2: Add the implementation file**

Add `docs/REFERENCE_READING_BACKLOG.md` to the repository-change list.

- [ ] **Step 3: Verify design linkage**

Run:

```bash
rg -n "9e444accbdbc2a70069d2e956760e5d1053f24e497cebd219ca8e756335a0143|REFERENCE_READING_BACKLOG" docs/superpowers/specs/2026-07-04-research-first-multi-venue-paper-design.md
```

Expected: the user source and its implementation artifact are both linked.

### Task 4: Add the source to Graphipy Funding

**Files:**
- Create: `/Users/insular/Graphipy maxi brain/projects/funding/raw/source_research/2026-07-04-funding-book-reference-backlog.md`
- Modify: `/Users/insular/Graphipy maxi brain/projects/funding/SOURCE_INDEX.md`
- Modify: `/Users/insular/Graphipy maxi brain/projects/funding/PROJECT.md`
- Modify: `/Users/insular/Graphipy maxi brain/projects/funding/CHANGELOG.md`

- [ ] **Step 1: Create the vault source note**

Record:

- source filename and SHA-256;
- status `to_review`;
- type `user_source`;
- the core reading route;
- the complete category map;
- the five-year classification rule;
- the rule that current official documentation controls changing facts;
- a link to the repository backlog and draft PR.

- [ ] **Step 2: Update the source index**

Add the source note with:

```text
Status: to_review
Usage: module-activated reference backlog before code
Validation: titles, editions, dates, methods, and applicability remain to verify
```

- [ ] **Step 3: Update the project summary**

Add a research rule stating that every behavior-changing module must activate and
review the relevant source backlog before coding.

- [ ] **Step 4: Update the changelog**

Record the addition as a research-governance update, not a Strategy v1 decision.

- [ ] **Step 5: Verify vault links**

Run:

```bash
rg -n "funding-book-reference-backlog|plus de cinq ans|module|source_lead|to_review" \
  "/Users/insular/Graphipy maxi brain/projects/funding/PROJECT.md" \
  "/Users/insular/Graphipy maxi brain/projects/funding/SOURCE_INDEX.md" \
  "/Users/insular/Graphipy maxi brain/projects/funding/raw/source_research/2026-07-04-funding-book-reference-backlog.md"
```

Expected: the project, index, and source note expose the same governance boundary.

### Task 5: Validate and publish the documentation update

**Files:**
- Stage only the repository files from Tasks 1–3.
- Leave unrelated Graphipy worktree changes unstaged.

- [ ] **Step 1: Validate repository Markdown**

Run:

```bash
git diff --check
! rg -n 'T''BD|T''ODO|PLACE''HOLDER' \
  AGENTS.md \
  docs/RESEARCH_SOURCE_MAP.md \
  docs/REFERENCE_READING_BACKLOG.md \
  docs/superpowers/specs/2026-07-04-research-first-multi-venue-paper-design.md
```

Expected: `git diff --check` exits 0 and the placeholder scan returns no matches.

- [ ] **Step 2: Review scope**

Run:

```bash
git status --short
git diff --stat
```

Expected: only the intended repository documentation files are listed.

- [ ] **Step 3: Commit**

Run:

```bash
git add AGENTS.md docs/RESEARCH_SOURCE_MAP.md docs/REFERENCE_READING_BACKLOG.md \
  docs/superpowers/specs/2026-07-04-research-first-multi-venue-paper-design.md \
  docs/superpowers/plans/2026-07-04-funding-reference-reading-backlog.md
git commit -m "Add Funding reference reading backlog"
```

Expected: one documentation commit on `codex/research-before-code`.

- [ ] **Step 4: Push to the existing draft PR**

Run:

```bash
git push origin codex/research-before-code
gh pr view 1 --repo Insular2895/Funding --json state,isDraft,commits,url
```

Expected: PR 1 remains open and draft, with the new commit present.

- [ ] **Step 5: Validate the vault without staging unrelated changes**

Run:

```bash
git -C "/Users/insular/Graphipy maxi brain" diff --check -- \
  projects/funding/PROJECT.md \
  projects/funding/SOURCE_INDEX.md \
  projects/funding/CHANGELOG.md \
  projects/funding/raw/source_research/2026-07-04-funding-book-reference-backlog.md
```

Expected: no whitespace errors in the Funding-specific vault changes.
