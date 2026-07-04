# Funding Phase -1 Research Foundation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Complete a venue-neutral, research-first Phase -1 documentation foundation without implementing trading logic.

**Architecture:** `SPEC.md` remains canonical, specialized contracts define data and validation, `RESEARCH_PLAN.md` orders research work, `RESEARCH_LIBRARY.md` routes resources, and one evidence-bounded venue sheet documents each candidate adapter. The strategy core sees normalized contracts; venue mechanics and restrictions stay in `VenueAdapter`, `VenueCapabilities`, and `VenueRules`.

**Tech Stack:** Markdown, YAML front matter, official venue and regulatory documentation, Git, GitHub draft PR.

---

### Task 1: Build the official venue research map

**Files:**
- Create: `docs/research/venues/binance.md`
- Create: `docs/research/venues/bybit.md`
- Create: `docs/research/venues/okx.md`
- Create: `docs/research/venues/hyperliquid.md`
- Create: `docs/research/venues/deribit.md`
- Create: `docs/research/venues/kraken.md`

- [ ] Collect current official URLs for funding, instruments, order books, fees,
  margin/liquidation, API limits, testnet/demo, and geographic restrictions.
- [ ] Give each sheet an `accessed_at: 2026-07-04` date and
  `research_status: preliminary_official_map`.
- [ ] Record `verified`, `partial`, `unsupported`, or `not_yet_verified` for every
  capability instead of guessing.
- [ ] Record the normalized fields and venue-specific fields that must be retained.
- [ ] Record risks, adapter decisions, unresolved questions, and recheck triggers.
- [ ] Verify each sheet contains sources, date, capabilities, limitations, risks,
  normalization, and design decisions.

### Task 2: Create the research program

**Files:**
- Create: `docs/RESEARCH_PLAN.md`
- Modify: `docs/RESEARCH_BEFORE_CODE.md`
- Modify: `docs/RESEARCH_SOURCE_MAP.md`

- [ ] Define R1 venue research, R2 data contracts, R3 scientific validation, R4
  low-cost deployment research, and R5 Phase 0 readiness.
- [ ] Define evidence states, claim records, freshness checks, contradiction
  handling, stop conditions, and research artefacts.
- [ ] Require exact source activation before any behavior-changing module.
- [ ] Link each research family to its venue sheets and library sections.
- [ ] Ensure sources older than five years require an applicability review and
  current confirmation for changeable facts.

### Task 3: Create the official research library

**Files:**
- Create: `docs/RESEARCH_LIBRARY.md`
- Create: `docs/REFERENCE_READING_BACKLOG.md`
- Modify: `AGENTS.md`

- [ ] Record provenance and SHA-256 for the user-provided reading list.
- [ ] Normalize the books, papers, official docs, vendor data, practitioner
  publications, and open-source repositories by category.
- [ ] Define the PDF-to-Markdown-only workflow and forbid direct PDF analysis.
- [ ] Add the structured resource-card schema required by the mission.
- [ ] Distinguish core Strategy v1 reading from future-product reading.
- [ ] Require module-relevant analysis before code without requiring every book to
  be read cover-to-cover.
- [ ] Route coding agents through the library and relevant extracted cards.

### Task 4: Create the normalized data contract

**Files:**
- Create: `docs/DATA_CONTRACT.md`
- Modify: `SPEC.md`

- [ ] Define `VenueCapabilities`, `VenueRules`, `MarketTick`, `FundingEvent`,
  `OrderBookSnapshot`, `SymbolFilters`, `FeeModel`, `Order`, `Fill`, `Position`,
  `MarginState`, `TargetHedge`, and `ActualHedge`.
- [ ] Define raw payload retention, event/receive timestamps, schema versions,
  precision, quality flags, and provenance.
- [ ] Define narrow venue ports and reject a broad exchange-aware strategy API.
- [ ] Define fail-closed behavior for missing or stale venue rules.
- [ ] Preserve the separation between decision hedge and execution hedge.

### Task 5: Create the scientific validation contract

**Files:**
- Create: `docs/VALIDATION_CONTRACT.md`
- Modify: `SPEC.md`
- Modify: `docs/STRATEGY_CONTRACT_V1.md`

- [ ] Define dataset manifests, symbols, period, granularity, funding-event
  coverage, fees, slippage, latency, gaps, and checksums.
- [ ] Require more than five effective years before a `tested_over_5y` claim.
- [ ] Define walk-forward, untouched out-of-sample, Monte Carlo, bootstrap,
  parameter sensitivity, stress, capacity, and regime tests.
- [ ] Define cfg-only pass/fail gates with no silent defaults.
- [ ] Define adapter-level replay and paper certification before live eligibility.
- [ ] Define allowed and disallowed validation conclusions.

### Task 6: Make the product venue-neutral

**Files:**
- Modify: `README.md`
- Modify: `SPEC.md`
- Modify: `ROADMAP.md`
- Modify: `docs/STRATEGY_CONTRACT_V1.md`
- Modify: `docs/FEATURES.md`

- [ ] Rename the product concept to
  `Single Exchange Spot/Perpetual Funding Arbitrage Engine`.
- [ ] Remove Binance from core strategy invariants and domain contracts.
- [ ] Keep Strategy v1 long spot plus short linear perpetual on the same venue,
  positive net funding only, target hedge ratio 1.0, and no intentional single leg.
- [ ] Move all venue rules behind adapter capabilities and venue rules.
- [ ] Keep Binance as the first reference data/replay/paper adapter, not a presumed
  French live venue.
- [ ] Add per-venue paper certification and live eligibility gates.
- [ ] Keep cross-exchange, basis, statistical arbitrage, market making, and ML
  outside Strategy v1.

### Task 7: Rebuild the Phase -1 roadmap

**Files:**
- Modify: `ROADMAP.md`
- Modify: `README.md`

- [ ] Define the Phase -1 deliverables and blocking completion checklist.
- [ ] Add R1 through R5 in dependency order.
- [ ] Require `pyproject.toml`, package tree, CLI contract, tests, `.env.example`,
  `.gitignore`, and document consistency before Phase 0.
- [ ] Preserve low-cost constraints: Python, Docker Compose, SQLite ledger,
  optional PostgreSQL, JSONL, Telegram, no Kubernetes, no live LLM.
- [ ] State explicitly that no business logic may start before Phase -1 approval.

### Task 8: Update the Funding vault memory

**Files:**
- Create: `/Users/insular/Graphipy maxi brain/projects/funding/raw/source_research/2026-07-04-funding-book-reference-backlog.md`
- Create: `/Users/insular/Graphipy maxi brain/projects/funding/raw/source_research/2026-07-04-phase-minus-one-research-foundation.md`
- Modify: `/Users/insular/Graphipy maxi brain/projects/funding/PROJECT.md`
- Modify: `/Users/insular/Graphipy maxi brain/projects/funding/DECISIONS.md`
- Modify: `/Users/insular/Graphipy maxi brain/projects/funding/OPEN_QUESTIONS.md`
- Modify: `/Users/insular/Graphipy maxi brain/projects/funding/INCOHERENCES.md`
- Modify: `/Users/insular/Graphipy maxi brain/projects/funding/RISK_REGISTER.md`
- Modify: `/Users/insular/Graphipy maxi brain/projects/funding/SOURCE_INDEX.md`
- Modify: `/Users/insular/Graphipy maxi brain/projects/funding/CHANGELOG.md`

- [ ] Record the user-approved venue-neutral direction as a project decision.
- [ ] Record the research library as `to_review`, not validated evidence.
- [ ] Correct the old Binance-live and PR-versus-main descriptions.
- [ ] Add venue eligibility, stale-source, false portability, and incomplete paper
  simulation risks.
- [ ] Link the new repository documents and draft PR.

### Task 9: Verify Phase -1 documentation

**Files:**
- All files changed by Tasks 1–8.

- [ ] Run `git diff --check`.
- [ ] Scan for placeholders using split shell literals so the plan itself does not
  trigger the scan.
- [ ] Verify all internal Markdown links resolve.
- [ ] Verify every venue sheet contains required headings.
- [ ] Verify Binance is absent from core invariants and present only in adapter or
  research contexts.
- [ ] Verify no trading implementation files were added.
- [ ] Verify only Funding-specific vault files changed.

### Task 10: Publish to the draft PR

**Files:**
- Stage only intended repository documentation.

- [ ] Review `git status --short` and `git diff --stat`.
- [ ] Commit the Phase -1 documentation in focused commits.
- [ ] Push `codex/research-before-code`.
- [ ] Confirm PR 1 remains draft and contains the new commits.
- [ ] Report what is documented, what is externally verified, what remains
  `not_yet_verified`, and what still blocks Phase 0.
