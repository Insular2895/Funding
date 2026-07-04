# Phase 0 Readiness

Status: `blocked_pending_phase_minus_one_review`
Last reviewed: 2026-07-04

## Rule

No business logic starts until every required row is accepted. `missing` is an
honest state, not permission to scaffold silently.

| Item | Current state | Required before Phase 0 |
|---|---|---|
| Research plan R1-R5 | present | User review |
| Venue maps | preliminary official maps | Resolve adapter-critical unknowns for first venue |
| Research library | present | Select first module reading set |
| Data contract | present | User review |
| Validation contract | present | User review |
| Strategy contract | venue-neutral draft | Cross-document consistency pass |
| `pyproject.toml` | missing | Define Python/tooling versions in Phase 0 plan |
| Package tree | missing | Create only after Phase 0 approval |
| CLI | missing | Approve command contract before implementation |
| Tests | missing | Approve adapter/core contract-test tree |
| `.env.example` | venue-neutral | Recheck required variables against first adapter |
| `.gitignore` | present | Recheck generated dataset and secret paths |
| README/SPEC/ROADMAP | updated in draft PR | Review and merge decision |
| Live venue | not selected | Not required for Phase 0; required before live work |

## Proposed Phase 0 skeleton

```text
funding_engine/
  config/
  domain/
  ports/
  adapters/
  strategy/
  risk/
  execution/
  reconciliation/
  observability/
tests/
  contract/
  unit/
  integration/
```

This is a proposed structure, not created code.

## Exit decision

Leaving Phase -1 requires explicit user approval after:

1. reading the Phase -1 documents;
2. resolving contradictions classified as blocking;
3. accepting the first Phase 0 implementation plan;
4. confirming that no live venue or profitability claim is implied.
