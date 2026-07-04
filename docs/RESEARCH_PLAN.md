# Research Plan

Status: `phase_minus_one_active`
Last reviewed: 2026-07-04

## Purpose

Funding is a research-first project. No behavior-changing implementation may start
until the relevant market mechanism, venue rules, data contract, failure modes,
and falsification tests are documented.

The repository is the project source of truth. Research outputs must distinguish:

```text
Facts
Assumptions
Inferences
Proposed decisions
Validated project decisions
Contradicting evidence
Validation still required
```

## Evidence states

- `discovery_lead`: useful lead, not individually checked.
- `identity_verified`: title, issuer, edition/version, and URL verified.
- `method_reviewed`: method and limitations reviewed.
- `claim_supported`: exact claim supported for the stated scope.
- `claim_partially_supported`: evidence is incomplete or context-dependent.
- `superseded`: replaced by a newer source.
- `rejected`: unreliable, irrelevant, or contradicted.

## Freshness

- Sources revised within five years are `recent`.
- Older sources are `older_than_5y` and require an applicability review.
- Sources without a verified publication or revision date are `date_unverified`.
- APIs, fees, funding schedules, product availability, margin rules, and
  regulation always require current official confirmation.

Older foundational books remain useful. Their numerical assumptions or descriptions
of current venues do not remain valid automatically.

## Phase R1 — Venue research

For Binance, Bybit, OKX, Hyperliquid, Deribit, and Kraken:

1. collect current official documentation;
2. map spot and linear perpetual availability;
3. map funding history, current/predicted funding, and schedules;
4. map instruments, filters, precision, order books, fees, and rate limits;
5. map margin, liquidation, insurance/backstop, and ADL;
6. map testnet/demo differences;
7. map geographic and product eligibility;
8. record raw fields that cannot be safely normalized;
9. write `docs/research/venues/<venue>.md`.

R1 does not select a live venue.

## Phase R2 — Data model

Complete `docs/DATA_CONTRACT.md` for:

- `VenueCapabilities`
- `VenueRules`
- `MarketTick`
- `FundingEvent`
- `OrderBookSnapshot`
- `SymbolFilters`
- `FeeModel`
- `Order`
- `Fill`
- `Position`
- `MarginState`
- `TargetHedge`
- `ActualHedge`

Every normalized object retains source, event time, receive time, schema version,
quality flags, and access to the raw venue payload.

## Phase R3 — Scientific validation

Complete `docs/VALIDATION_CONTRACT.md`:

- frozen datasets and manifests;
- symbols, periods, granularity, and funding-event coverage;
- fees, slippage, latency, and market impact;
- lookahead, survivorship, missing data, and delistings;
- walk-forward and untouched out-of-sample;
- bootstrap, Monte Carlo, parameter sensitivity, and capacity;
- stress scenarios and cfg-only pass/fail gates;
- more-than-five-year claims only when effective usable history permits.

## Phase R4 — Low-cost operations research

Default constraints:

- Python;
- Docker Compose;
- SQLite ledger;
- PostgreSQL optional when measured needs justify it;
- GitHub Actions where useful;
- JSONL audit logs;
- lightweight metrics and Telegram alerts;
- no Kubernetes for v1;
- no LLM in the live engine;
- research and ML offline;
- free official APIs preferred, with data cost recorded.

## Phase R5 — Phase 0 readiness

Phase 0 remains blocked until all are reviewed:

- `pyproject.toml`;
- package and test tree;
- CLI contract;
- configuration schema;
- `.env.example`;
- `.gitignore`;
- adapter contract-test approach;
- README/SPEC/ROADMAP consistency;
- no unresolved core strategy contradiction;
- explicit user approval to leave Phase -1.

## Research note template

```markdown
# Research note — <falsifiable question>

Status: draft_to_validate
Scope:
Repository contracts reviewed:
Library sections activated:
Sources reviewed:
Source ages:

## Facts
## Assumptions
## Inferences
## Contradicting evidence
## Risks and failure modes
## Proposed contract change
## Falsification and tests
## Validation still required
```

## Stop conditions

Stop before implementation when:

- the exact mechanism is not understood;
- only a video, vendor claim, or unverified citation supports the proposal;
- the source date or product scope is unknown;
- costs or adverse scenarios are absent;
- the proposal mixes Strategy v1 with a future product;
- the relevant contract has not been updated and validated.
