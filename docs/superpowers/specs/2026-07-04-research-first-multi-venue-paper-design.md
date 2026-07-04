# Funding Bot — Research-first, multi-venue paper validation design

Status: `validated_design_to_review`
Date: 2026-07-04
Scope: research governance, reproducibility, venue adapters, paper certification,
decision hedge, execution hedge, and live eligibility

## 1. Decision summary

Funding Bot will be built as a venue-neutral cash-and-carry engine with
venue-specific adapters.

Binance remains the first reference venue for public market data, historical
research, replay, and paper execution. It is not assumed to be a legal live venue
for a French resident.

No venue may become a live candidate until its own adapter has passed replay,
live-data paper, reconciliation, recovery, and eligibility gates. Paper validation
on Binance does not certify another venue.

The first production strategy remains:

```text
long spot + short linear perpetual on the same venue
```

Cross-exchange funding, dated-futures basis, statistical arbitrage, market making,
treasury allocation, and machine-learning adaptation remain outside Strategy v1.

## 2. Source provenance

This design consolidates:

- the canonical repository contracts at commit
  `e38b80e63d25b291214838eea9d19035fb7bcbdd`;
- the research-before-code branch at commit
  `4eaa2f9f22ab0a103ec1069660f8ba64076c3750`;
- the user research brief received on 2026-07-04:
  `pasted-text.txt`;
- SHA-256 of that brief:
  `8c888f6fcbecf3b98439ac7d0095e44975576afb426b7d1f277f47b3bcf489d6`;
- the Graphipy Funding project and its historical repository snapshot;
- current official regulatory and venue documentation reviewed during design.
- the user book/reference backlog received on 2026-07-04:
  `Livre crypto trading .md`;
- SHA-256 of that backlog:
  `9e444accbdbc2a70069d2e956760e5d1053f24e497cebd219ca8e756335a0143`.

The user research brief is a source map, not validated evidence. Every cited
paper, book, repository, venue ranking, formula, or operational claim must be
verified before it can support implementation or a strategy decision.

## 3. Goals

The design must make it possible to:

1. identify exactly which evidence supports each strategy rule;
2. distinguish current facts from older foundational knowledge;
3. reconstruct every research dataset and experiment;
4. test whether the strategy remains viable across more than five years;
5. keep decision hedging separate from execution hedging;
6. adapt the same core engine to multiple venues without hiding venue differences;
7. paper-test every venue-specific adapter before live consideration;
8. prevent an ineligible venue from being activated in live mode;
9. explain every no-trade, entry, repair, unwind, and exit decision.

## 4. Non-goals

This design does not:

- validate profitability;
- select the future live venue;
- authorize live trading;
- authorize leverage or capital amounts;
- validate the research brief's citations;
- add multi-strategy capital allocation to Strategy v1;
- treat five years of backtest history as sufficient evidence by itself;
- promise that an adapter abstraction removes exchange-specific risk.

## 5. Research governance

### 5.1 Source classes

Every source must have one of these classes:

| Class | Purpose | Examples |
|---|---|---|
| `official_current` | Current changeable fact | API, fees, margin, funding schedule, regulation |
| `primary_research` | Empirical or theoretical evidence | paper, working paper, official dataset |
| `foundational_reference` | Durable conceptual framework | books on microstructure or backtest design |
| `implementation_reference` | Engineering pattern to inspect | maintained open-source repository |
| `discovery_lead` | Lead requiring independent verification | video, article, unverified citation |
| `user_source` | User-provided research input | the 2026-07-04 brief |

### 5.2 Five-year freshness rule

Age is measured from the source publication or latest material revision date to
the research run date.

- `age_years <= 5`: mark `recent`.
- `age_years > 5`: mark `older_than_5y`.
- unknown publication or revision date: mark `date_unverified`.

The five-year rule is a review trigger, not an automatic rejection rule.

Sources older than five years may be used only when the research note explains:

1. why the mechanism remains relevant;
2. which market, venue, product, or regulation changes could invalidate it;
3. which current primary source was used to confirm present applicability;
4. whether the source is conceptual or supports a numerical assumption.

Changeable facts must never rely only on an older source. API behavior, fees,
funding intervals, margin rules, product availability, venue eligibility, and
regulation require a current official source at implementation time and another
check before live activation.

### 5.3 Source registry

Implementation will add a machine-readable source registry. Each entry must
contain:

```yaml
source_id:
title:
authors_or_issuer:
source_class:
url_or_identifier:
publication_date:
last_material_revision:
accessed_at:
age_bucket:
exact_claims_supported:
strategy_scope:
venue_scope:
status:
limitations:
recheck_trigger:
content_hash_if_local:
license_or_usage_limits:
```

Allowed statuses:

- `discovery_lead`
- `identity_verified`
- `method_reviewed`
- `claim_supported`
- `claim_partially_supported`
- `superseded`
- `rejected`

No source becomes `claim_supported` merely because it appears in the user brief or
an existing bibliography.

### 5.4 Claim register

Research notes and pull requests must separate:

```text
Facts:
Assumptions:
Inferences:
Proposed decisions:
Validated project decisions:
Contradicting evidence:
Validation still required:
```

Each behavior-changing rule must point to:

- one or more source IDs;
- the exact claim used;
- the experiment that could falsify the rule;
- the affected contract section;
- the user validation that authorized the change.

### 5.5 Research sequence before building a module

For each module:

1. formulate one falsifiable question;
2. activate the relevant source-map section;
3. verify source identity and freshness;
4. review official and primary evidence;
5. inspect open-source implementations only for patterns and failure modes;
6. record contradictions and data limitations;
7. define the experiment and rejection criteria;
8. update the canonical contract after user validation;
9. implement the smallest vertical slice;
10. run replay, paper, and adversarial tests appropriate to the module.

## 6. Strategy durability over more than five years

### 6.1 Meaning of the requirement

The project may claim `tested_over_5y` only when the effective evaluation period
contains more than five calendar years of usable, timestamped market and funding
data after quality exclusions.

A venue or instrument with a shorter history must be marked
`insufficient_history_for_5y_claim`. It may still be researched or paper-tested,
but its short history cannot be silently combined with another venue's history to
claim five-year durability.

### 6.2 Dataset manifest

Every dataset must ship with a manifest containing:

- venue and legal entity where relevant;
- spot and perpetual instrument identifiers;
- contract type and settlement asset;
- first and last timestamp;
- expected and observed funding events;
- missing intervals and excluded periods;
- raw endpoints or files;
- retrieval parameters and pagination;
- schema version;
- timezone and clock assumptions;
- content checksums;
- builder code commit;
- known survivorship and delisting limitations.

### 6.3 Required evaluation

The strategy must be evaluated through:

- calendar-year and rolling-window results;
- expanding and rolling walk-forward tests;
- untouched out-of-sample periods;
- bull, bear, sideways, high-volatility, and deleveraging regimes;
- funding compression and funding-sign-flip periods;
- exchange outage, missing-data, stale-data, and latency stress;
- increased fees, spread, slippage, and market-impact stress;
- stablecoin, margin, liquidation, and ADL stress where applicable;
- parameter sensitivity and multiple-testing controls;
- capacity analysis at multiple capital levels;
- comparison of expected and actually capturable funding.

All numerical pass/fail thresholds are cfg-only and mandatory. A validation run
with a missing threshold is invalid; the engine must not supply silent defaults.

### 6.4 Durability claims

Allowed conclusions:

- `failed`
- `insufficient_data`
- `historically_robust_under_tested_conditions`
- `paper_candidate`

Disallowed conclusion:

```text
profitable for five years => safe or profitable for the next five years
```

Historical durability is evidence against fragility, not proof of future returns.

## 7. Decision hedge and execution hedge

The system must model two separate hedges.

### 7.1 Decision hedge

The decision hedge is the intended portfolio produced from information available
at decision time.

It includes:

- target spot quantity;
- target perpetual quantity;
- target USD notional per leg;
- contract multiplier and quantity conversion;
- target delta;
- target hedge ratio;
- price and timestamp used for sizing;
- safety haircut;
- reason codes and source snapshots.

The decision engine outputs a `TargetHedge`. It never assumes that the target was
filled.

### 7.2 Execution hedge

The execution hedge is the actual state reconstructed from acknowledgements,
fills, fees, balances, and venue positions.

It includes:

- actual filled quantity and average price per leg;
- actual delta and notional;
- hedge error;
- unmatched exposure duration;
- maximum unmatched notional;
- notional-seconds while unhedged;
- repair and unwind actions;
- repair cost;
- time to return within the hedge tolerance;
- reconciliation status.

The execution and reconciliation layers output an `ActualHedge`.

### 7.3 Hard separation

```text
TargetHedge != ActualHedge
```

No position may be reported as hedged from submitted orders alone.

Any material mismatch must enter an explicit degraded state:

- `spot_only`
- `perp_only`
- `notional_mismatch`
- `unknown_order_state`
- `unknown_fill_state`
- `position_reconciliation_failed`

The recovery policy must choose repair or unwind using venue-specific capabilities
and bounded risk rules. An unresolved mismatch must prevent new entries.

## 8. Venue-neutral core and venue-specific adapters

### 8.1 Core ports

The core depends on narrow capability ports:

```text
MarketDataPort
FundingPort
TradingRulesPort
ExecutionPort
AccountPort
ReconciliationPort
ClockPort
```

A single broad `Exchange` interface is rejected because it encourages false
equivalence between venues.

### 8.2 Raw and normalized data

Adapters return normalized domain objects plus:

- the raw venue payload;
- source endpoint or stream;
- exchange event time;
- local receive time;
- normalization version;
- data-quality flags;
- capability and precision metadata.

Venue-specific fields must not be discarded merely because another venue lacks
them.

### 8.3 Binance's role

Binance is the first adapter for:

- public historical funding;
- funding schedule and contract metadata;
- spot and perpetual prices;
- order-book and trade data where obtainable;
- deterministic replay;
- live-market-data paper execution.

Authenticated and live execution remain disabled unless a later eligibility
review explicitly validates the relevant legal entity, product, account, and
French-resident access.

### 8.4 Later venue adapters

Each additional venue begins as a separate research and adapter project. It must
document:

- funding formula and settlement schedule;
- contract and collateral model;
- order and partial-fill semantics;
- fee and rebate model;
- precision, minimum size, and notional limits;
- margin, liquidation, insurance, and ADL rules;
- rate limits, WebSocket behavior, and outage behavior;
- testnet and paper limitations;
- historical data coverage;
- regulatory and geographic eligibility.

## 9. Paper certification per venue

Paper validation belongs to an adapter, not to the engine globally.

Allowed adapter statuses:

- `research_only`
- `replay_validated`
- `paper_in_progress`
- `paper_certified`
- `testnet_validated`
- `live_candidate`
- `live_validated`
- `suspended`

### 9.1 Certification path

```text
official documentation reviewed
-> capability matrix completed
-> adapter contract tests
-> historical replay
-> live-data shadow mode
-> live-data paper execution
-> restart and outage drills
-> reconciliation report
-> paper certification review
-> testnet if representative and available
-> regulatory and account eligibility review
-> explicit user live decision
-> micro-live
```

### 9.2 Paper evidence

Paper certification requires evidence covering:

- multiple funding cycles;
- normal and stressed spreads;
- partial and missed fills;
- funding changes near settlement;
- stale or missing market data;
- REST and WebSocket disconnects;
- rate-limit responses;
- process restart with open simulated positions;
- duplicate-order prevention;
- target-versus-actual hedge tracking;
- repair and unwind;
- funding, fee, PnL, and balance reconciliation;
- deliberate no-trade scenarios.

The observation period and pass/fail thresholds must be configured and reviewed
before the run. Missing gates invalidate certification.

Paper fills must be derived from observable venue data and an explicit conservative
fill model. They must not assume that every order at the best bid or ask fills.

### 9.3 No certification transfer

- Binance paper certification does not certify Bybit, OKX, Deribit, Hyperliquid,
  or another venue.
- A testnet pass does not replace live-data paper because testnet liquidity may be
  artificial.
- A live-data paper pass does not prove real fill quality.
- A venue upgrade or material API, fee, margin, or product change can suspend an
  existing certification and trigger revalidation.

## 10. Live eligibility gate

Live activation requires a dated eligibility record for:

- user country and residency;
- operating entity;
- specific spot and derivative products;
- API and automated-trading access;
- account type;
- current regulatory authorization;
- platform terms;
- tax and reporting obligations;
- source URLs and access dates.

The gate must fail closed.

An undocumented, expired, ambiguous, or regionally blocked product cannot become
`live_candidate`.

As of the design date, Binance France's prior PSAN registration is recorded by the
AMF as expired on 2026-07-02 following the end of the MiCA transition. This fact
must be rechecked from official registers when venue selection begins. It is not a
permanent conclusion about all future Binance entities or products.

## 11. Data and decision flow

```text
Raw venue data
-> timestamp and integrity checks
-> normalized data plus raw payload
-> venue funding economics
-> opportunity and risk assessment
-> TargetHedge
-> execution plan
-> venue adapter
-> acknowledgements and fills
-> ActualHedge
-> reconciliation
-> repair, unwind, hold, or exit
-> immutable audit and replay artifacts
```

The same core pipeline is used for backtest, replay, paper, testnet, and live.
Clock, data source, execution adapter, and account adapter change by mode.

## 12. Error handling

The engine must fail closed for:

- stale or inconsistent timestamps;
- unknown funding schedule;
- missing fee or trading-rule data;
- unsupported venue capability;
- unknown order or fill state;
- reconciliation failure;
- invalid or expired eligibility;
- missing strategy or certification threshold.

Errors must produce stable reason codes and auditable transitions. Silent fallback
to a default fee, leverage, interval, precision, fill, or eligibility assumption is
forbidden.

## 13. Testing strategy

### 13.1 Core tests

- deterministic decision output from frozen inputs;
- no lookahead;
- cfg-only thresholds;
- stable reason codes;
- TargetHedge sizing and invariants;
- ActualHedge reconstruction;
- state-machine transitions;
- idempotence and restart recovery.

### 13.2 Adapter contract tests

Every venue adapter must pass the same behavioral contracts while documenting
unsupported capabilities and venue-specific extensions.

### 13.3 Adversarial tests

- one leg filled and the other rejected;
- partial fill followed by disconnect;
- duplicate acknowledgement;
- fill received after timeout;
- funding timestamp or interval changes;
- precision and minimum-notional changes;
- REST snapshot and WebSocket state diverge;
- stablecoin or collateral shock;
- eligibility record expires while paper is running.

### 13.4 Research reproducibility tests

- dataset manifest validates;
- hashes match;
- source registry entries contain required dates and statuses;
- old sources include applicability reviews;
- run artifacts identify code, config, dataset, and source-registry versions;
- repeated replay with the same inputs produces the same outputs.

## 14. Delivery phases

### Phase R-1 — Source registry

- verify the identity of every source lead in the user brief;
- record publication and revision dates;
- apply the five-year freshness classification;
- verify current official venue and regulatory sources;
- reject, supersede, or narrow unsupported claims.

### Phase R-0 — Reproducible datasets

- implement manifests, schemas, hashes, and data-quality reports;
- build more-than-five-year datasets where genuinely available;
- mark venues or instruments with insufficient history.

### Phase 0 — Core vertical slice

- implement domain models, deterministic replay, TargetHedge, ActualHedge,
  reconciliation, reason codes, and audit output;
- no live trading.

### Phase 1 — Binance reference adapter

- implement public data, historical replay, capability metadata, and conservative
  paper fills;
- live execution disabled.

### Phase 2 — Binance paper certification

- run live-data paper, failure drills, and reconciliation;
- use findings to harden adapter contracts.

### Phase 3 — Additional venue paper adapters

- research and implement at least one legally plausible venue;
- certify each adapter independently;
- compare data quality, operational risk, execution behavior, and net opportunity.

### Phase 4 — Strategy durability

- run more-than-five-year evaluation where data permits;
- conduct walk-forward, regime, capacity, and stress tests;
- issue only an allowed durability conclusion.

### Phase 5 — Live venue selection

- refresh legal and product eligibility;
- compare only paper-certified venues;
- validate the chosen venue's authenticated/testnet path;
- require an explicit user decision before micro-live.

## 15. Repository changes after design approval

The implementation plan will update or add:

- `AGENTS.md`
- `README.md`
- `ROADMAP.md`
- `SPEC.md`
- `docs/RESEARCH_BEFORE_CODE.md`
- `docs/RESEARCH_SOURCE_MAP.md`
- `docs/REFERENCE_READING_BACKLOG.md`
- `docs/STRATEGY_CONTRACT_V1.md`
- `docs/SOURCE_REGISTRY.yaml`
- `docs/RESEARCH_REPRODUCIBILITY_CONTRACT.md`
- `docs/VENUE_CAPABILITY_MATRIX.md`
- `docs/PAPER_CERTIFICATION_CONTRACT.md`
- `docs/LIVE_ELIGIBILITY_CONTRACT.md`

The plan must avoid duplicating rules across documents. `SPEC.md` remains
canonical; specialized contracts hold operational detail; the source registry
holds source metadata.

## 16. Vault changes after design approval

The Graphipy Funding project will be updated to:

- record this design and its status;
- correct the distinction between the open research PR and canonical `main`;
- add the user brief as a `user_source` with hash and `to_review` status;
- add the five-year source and strategy-durability requirements;
- add venue-specific paper certification as a project requirement;
- separate decision hedge from execution hedge;
- record Binance as reference data/paper venue, not an assumed French live venue;
- update questions, risks, source index, incoherences, and changelog.

No idea in the user brief becomes a validated Strategy v1 decision merely through
this import.

## 17. Acceptance criteria for this design

The design is ready for implementation planning when the user confirms that:

1. the five-year source rule is a review rule, not a ban on older books or papers;
2. the strategy must be tested over more than five years when data genuinely
   supports that claim;
3. decision and execution hedges remain separate;
4. every venue requires its own paper certification;
5. Binance is a reference data/paper adapter, not a presumed live venue in France;
6. live venue selection happens only after paper comparison and a refreshed
   eligibility review.

## 18. External sources reviewed during design

- AMF — end of the French PSAN/MiCA transition:
  https://www.amf-france.org/fr/actualites-publications/actualites/lamf-rappelle-que-la-periode-transitoire-pour-les-psan-pour-continuer-de-fournir-des-services-sur
- AMF — PSAN registration history, including Binance France:
  https://www.amf-france.org/fr/espace-professionnels/fintech/mes-relations-avec-lamf/prestataires-de-services-sur-actifs-numeriques-psan/obtenir-un-enregistrement-un-agrement-psan
- AMF — current white list:
  https://protectepargne.amf-france.org/acteurs-listes-blanches/psanpsca
- ESMA — treatment of perpetual futures that may qualify as CFDs:
  https://www.esma.europa.eu/press-news/esma-news/esma-reminds-firms-their-obligations-under-cfd-product-intervention-measures
- Binance — funding history:
  https://developers.binance.com/docs/derivatives/usds-margined-futures/market-data/rest-api/Get-Funding-Rate-History
- Binance — funding interval, cap, and floor adjustments:
  https://developers.binance.com/docs/derivatives/usds-margined-futures/market-data/rest-api/Get-Funding-Rate-Info
- CCXT — unified funding-rate structures and limitations:
  https://github.com/ccxt/ccxt/wiki/manual
- Hyperliquid — venue-specific funding mechanics:
  https://hyperliquid.gitbook.io/hyperliquid-docs/trading/funding

These URLs were checked during design on 2026-07-04. They remain subject to the
freshness and recheck rules above.
