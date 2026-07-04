# Data Contract

Status: `phase_minus_one_contract`
Last reviewed: 2026-07-04

## Boundary

The strategy is venue-neutral. It consumes normalized domain objects and narrow
ports. Venue formulas, precision, filters, order semantics, and margin rules stay
inside the adapter.

```text
Venue APIs -> VenueAdapter -> normalized domain -> strategy/risk
                                      |
                                      -> raw payload + provenance
```

## Ports

- `MarketDataPort`
- `FundingPort`
- `TradingRulesPort`
- `ExecutionPort`
- `AccountPort`
- `ReconciliationPort`
- `ClockPort`

A broad generic `Exchange` interface is forbidden: it would hide capability gaps
and create false equivalence between venues.

## Common metadata

Every object contains:

```text
venue_id
instrument_id
event_time
received_time
schema_version
source_endpoint_or_stream
quality_flags
raw_payload_ref
```

Numeric exchange values enter as exact strings/decimals. Binary float must not be
used for order quantity, price, fee, or notional accounting.

## VenueCapabilities

Tri-state values: `supported`, `unsupported`, `unknown`.

```text
spot
linear_perpetual
funding_history
current_funding
predicted_funding
funding_schedule
open_interest
order_book
user_fee_rate
margin_state
liquidation_state
testnet
demo
ioc
reduce_only
client_order_id
user_stream
```

Unknown is not false and never becomes supported through a default.

## VenueRules

Versioned snapshot:

```text
maker_fee
taker_fee
funding_interval
funding_cap
funding_floor
contract_type
contract_multiplier
settlement_asset
leverage_brackets
maintenance_margin_rules
timestamp_precision
rate_limits
order_constraints
api_limitations
effective_from
observed_at
source_refs
```

Strategy code may query these rules but may not define them.

## MarketTick

```text
spot_bid
spot_ask
spot_mid
perp_bid
perp_ask
perp_mark
perp_index
open_interest
venue_status
```

All prices are optional at ingestion but the decision gate declares which are
mandatory. Missing required values produce `NO_TRADE`.

## FundingEvent

```text
funding_rate
funding_time
payment_notional_basis
mark_or_oracle_price
interval
cap
floor
is_settled
is_prediction
prediction_horizon
```

Current, previous, next, predicted, and settled funding are separate concepts.

## OrderBookSnapshot

```text
sequence_id
previous_sequence_id
bids: list[price, quantity, order_count?]
asks: list[price, quantity, order_count?]
depth
checksum
snapshot_or_delta
```

Sequence gaps invalidate the book until resynchronization.

## SymbolFilters

```text
price_tick
quantity_step
min_quantity
max_quantity
min_notional
max_notional
price_bands
allowed_order_types
effective_from
```

Filters are refreshed and versioned. They are never hard-coded in strategy logic.

## FeeModel

```text
maker_rate
taker_rate
fee_asset
rebate_rules
tier_basis
observed_at
effective_from
```

Backtests use the fee level knowable at the simulated time or a conservative
declared scenario.

## Order and Fill

`Order`:

```text
client_order_id
venue_order_id?
side
venue_leg: spot | perpetual
type
time_in_force
quantity
limit_price?
reduce_only
status
created_at
updated_at
```

`Fill`:

```text
venue_trade_id
venue_order_id
quantity
price
fee
fee_asset
liquidity_role
event_time
```

Submitted, acknowledged, partially filled, filled, canceled, rejected, expired,
and unknown are distinct states.

## Position and MarginState

`Position` separates spot inventory and perpetual exposure. `MarginState` records
initial margin, maintenance margin, available collateral, liquidation price or
equivalent risk measure, ADL/backstop indicators, and source timestamp.

An estimated liquidation price is not treated as an exchange guarantee.

## Decision hedge and execution hedge

`TargetHedge` is the intended hedge:

```text
target_spot_quantity
target_perp_quantity
target_notional_per_leg
target_delta
target_ratio
sizing_prices
decision_time
reason_codes
```

`ActualHedge` is reconstructed from fills and venue state:

```text
actual_spot_quantity
actual_perp_quantity
actual_notional_per_leg
actual_delta
hedge_error
unhedged_notional_seconds
max_unhedged_notional
reconciliation_status
```

`TargetHedge != ActualHedge`. Submitted orders never prove a hedge.

## Fail-closed rules

No new entry when:

- required capabilities are unknown or unsupported;
- venue rules are missing, stale, or outside their effective period;
- timestamps are inconsistent;
- the order book has a sequence gap;
- fee or funding semantics are ambiguous;
- account or position reconciliation fails;
- quantity cannot be represented exactly under symbol filters.
