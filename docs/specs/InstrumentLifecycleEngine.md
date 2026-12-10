# InstrumentLifecycleEngine

**Statut : contrat cible, non implémenté.** Phase 1/6 · Destination proposée : `funding_bot/data/instrument_lifecycle.py + risk/lifecycle_guard.py`.
Le [SPEC](../../SPEC.md) reste canonique ; [contrat adaptateurs](../EXCHANGE_ADAPTER_CONTRACT.md), [contrat stratégique](../STRATEGY_CONTRACT_V1.md) et [index](MODULE_INDEX.md) s'appliquent. Les valeurs non calibrées sont bloquantes pour l'activation correspondante ; les exemples ne sont pas des seuils de production.

## Purpose
Prévenir le risque de retrait de cotation, suspension et changement économique/technique sur chaque venue.
## Responsibilities
Adapter principe Godzilla monitor ; collecter statut officiel et annonces détaillées, mapper instruments, dates effectives, dédupliquer et déclencher garde/notification.
## Non-responsibilities
Ne déclenche pas d'ordre aveugle depuis titre/regex ; ne garantit pas une sortie possible ; pas de trading sur annonce non vérifiée.
## Inputs
Official instrument status/API, official announcements content, observed/effective/available timestamps, affected product/venue/instrument, fee/margin/funding metadata changes, positions and entitlement.
## Outputs
LifecycleEvent {event_id,source,hash,kind,instrument_key,scope,observed_at,available_at,effective_at,verified,metadata_version}; LifecycleAssessment {status,entry_allowed,review_deadline,reason_codes,action_recommendation}.
## Dependencies
InstrumentRegistry, CapabilityRegistry, FundingEngine, FeeEngine, MarginAndLiquidationEngine, Ledger, RiskEngine, Telegram.
## State
States VERIFIED_ACTIVE, CHANGE_PENDING, DELIST_PENDING, SUSPENDED, RETIRED, UNKNOWN ; evidence freshness separate. Idempotent event processing and version history. Pending status persists restart.
## Algorithms / formulas
Verified active+fresh -> eligible for further gates. Verified future fee/funding/margin/contract change -> CHANGE_PENDING, refresh affected assumptions; no entries if model/eligibility not validated for holding horizon. Delist notice confirmed for either leg -> DELIST_PENDING, block OPEN/ROTATE into instrument, plan exit before effective time with configurable buffer and legal/execution constraints. Suspension -> SUSPENDED, block entries, reconcile actual tradability and permitted recovery. Retired -> RETIRED, no new orders; existing claim reconciliation. Conflict/unmapped/expired -> UNKNOWN, pause affected entry (scope conservatively), review. Resume only on verified official evidence and refreshed constraints, not disappearance of notice. Use content + status + exact mapping; date timezone to UTC. Godzilla source monitor lines 158–275/282–359/362–383/392–487; title-only and undocumented endpoint not sufficient. Telegram is advisory, guard internal.
## Invariants
All changes effective-dated and replayable, no missing=active, no duplicate events, no automatic re-enable, exits only lawful and supported. C0 unchanged.
## Failure modes
API stale, ambiguous symbol, announcement without ticker, contradictory sources, change while position open, webhook failure : stable reason and blocked affected entry, escalation/reconcile; notification failure cannot bypass guard.
## Risk interactions
RiskEngine uses eligibility and exit review; hard safety exit overrides min-hold ; cannot increase risk; lifecycle unknown not automatically claim closure.
## Performance requirements
Polling/refetch cadence by venue cfg and limits, no synchronous network in decision path ; measure discovery delay.
## Metrics
announcement_detection_lag, lifecycle_unknown_count, duplicate_events, overdue_exit_review, notification_failures, state_changes.
## Persistence
Raw announcement hash/url, normalized events/versions, seen IDs in ledger, status history, notification delivery status; replay point-in-time.
## Configuration
lifecycle.sources, refresh/TTL, pre_effective_exit_buffer, approved mappings, escalation policy, retry budget ; no fixed 24h requirement.
## Tests
LC-01 title missing symbol ; LC-02 spot-only delist blocks pair ; LC-03 funding interval change ; LC-04 margin/fee change ; LC-05 duplicate/reboot ; LC-06 ambiguous/conflict ; LC-07 notification outage ; LC-08 stale status ; LC-09 position at suspension/unknown ; LC-10 verified resume.
## Maturity / acceptance
P1 monitor/guard and replay, P6 official source and account-specific exit/reconciliation fixtures verified.
## Open calibrated parameters
Official sources, refresh cadence and exit buffer per venue ; event parsing rules and coverage review; no guarantee announcement feed complete.
