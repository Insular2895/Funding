---
venue: deribit
accessed_at: 2026-07-04
research_status: preliminary_official_map
live_france_status: not_yet_verified
---

# Venue Research — Deribit

## Official sources

- API home/test environment: https://docs.deribit.com/
- Instruments: https://docs.deribit.com/api-reference/market-data/public-get_instruments
- Order book: https://docs.deribit.com/api-reference/market-data/public-get_order_book
- WebSocket book: https://docs.deribit.com/subscriptions/orderbook/bookinstrument_nameinterval
- Rate limits: https://docs.deribit.com/articles/rate-limits
- Fees: https://support.deribit.com/hc/en-us/articles/25944746248989-Fees

## Capabilities

| Capability | Status | Notes |
|---|---|---|
| Spot / perpetual | verified | Instrument API exposes both families |
| Same-venue compatible pair | not_yet_verified | Must validate asset, quote, and settlement compatibility |
| Funding history | partial | Current funding is exposed; history endpoint/coverage needs validation |
| Predicted funding | not_yet_verified | No assumption from `current_funding` |
| Open interest / order book | verified | REST and sequence-aware WebSocket |
| Fees | verified | Instrument fields and fee schedule; changes are announced |
| Margin / liquidation | verified | Position and instrument metadata expose relevant fields |
| Testnet | verified | `test.deribit.com` is documented |
| Rate limits | verified | Credit-based plus order-to-volume controls |
| Filters/tick/step | verified | Instrument metadata includes tick, amount, multiplier |
| IOC / reduce-only | partial | Trading API must be mapped in implementation research |

## Limitations and risks

- Inverse and linear instruments use different amount units.
- REST polling is discouraged for time-sensitive data.
- Fee changes may have future effective dates.
- Spot/perp availability and French eligibility require exact product verification.

## Normalization

Retain instrument type, contract size, amount unit, price index, settlement asset,
book state, `change_id` chain, `funding_8h`, `current_funding`, max leverage, and
commission fields.

## Adapter decisions

- WebSocket sequence validation is mandatory.
- Inverse products are out of Strategy v1 unless the contract is explicitly
  changed.
- Testnet evidence does not certify mainnet fills.

## Open validation

- Linear same-venue spot/perp construction.
- Historical funding endpoint and coverage.
- IOC/reduce-only exact semantics.
- French product eligibility.
