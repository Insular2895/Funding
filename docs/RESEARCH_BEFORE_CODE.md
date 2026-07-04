# Research Before Code

## Purpose

Funding Bot handles capital, exchange mechanics, market data, and multi-leg
execution. A plausible implementation can still be financially wrong. Research is
therefore a blocking input to strategy and architecture changes, not a cleanup task
performed after coding.

This workflow does not replace `SPEC.md`. It determines what evidence must exist
before proposing a change to the canonical contract.

## Required workflow

### 1. Frame the question

Write one falsifiable question. Examples:

- Does a conservative funding estimator improve net out-of-sample edge?
- Which venue fields are required to reconstruct the actual funding schedule?
- Does a proposed execution policy remain viable after fees, slippage, partial fills,
  and latency?

### 2. Activate the relevant sources

Read `docs/RESEARCH_PLAN.md`, the relevant section of
`docs/RESEARCH_SOURCE_MAP.md`, the module-specific library/backlog sections, the
venue sheet, and the existing repository contract. Prefer this order:

1. official exchange, protocol, or regulator documentation;
2. peer-reviewed or institution-grade research;
3. reference books;
4. maintained open-source implementations;
5. practitioner articles and videos as leads only.

For changing facts such as APIs, fees, funding schedules, margin rules, or product
availability, verify the current official source.

Classify every source as `recent`, `older_than_5y`, or `date_unverified`. Older
sources require an applicability note; changing facts always require current
official confirmation.

### 3. Separate evidence from decisions

The research note or PR must use these labels:

```text
Facts:
Assumptions:
Inferences:
Risks and failure modes:
Proposed change:
Validation still required:
```

A source can support a proposal. It cannot silently become a product decision.

### 4. Test the proposal adversarially

At minimum, examine:

- fees, spread, slippage, latency, and market impact;
- data gaps, timestamp alignment, survivorship bias, and lookahead;
- funding flips, basis movement, margin pressure, and partial fills;
- capacity, crowding, regime changes, and strategy decay;
- counterparty, API, operational, and recovery risk;
- whether a simpler or reversible version can answer the question first.

### 5. Update contracts before behavior

If the proposal changes behavior, interfaces, conventions, strategy, or risk:

1. update `SPEC.md`;
2. update the relevant specialized contract;
3. obtain explicit validation;
4. implement a vertical slice with tests;
5. validate out-of-sample and in paper-live before any live decision.

## Research note template

```markdown
# Research note - <question>

Status: draft_to_validate
Scope: Funding Bot v1 | future product candidate | shared research engine

## Repository contracts reviewed

## Sources reviewed

## Facts

## Assumptions

## Inferences

## Risks and failure modes

## Proposed change

## Falsification and test plan

## Contract impact

## Validation still required
```

## Stop conditions

Do not start behavior-changing code when:

- the exact market mechanism is not understood;
- the only support is a video, blog, vendor claim, or unverified citation;
- costs or failure modes are absent from the model;
- the proposal mixes Funding Bot v1 with a future product;
- the required `SPEC.md` change has not been validated.
- a required book/PDF exists only as an unanalyzed PDF rather than extracted Markdown;
- the venue capability or live-product eligibility is unknown.
