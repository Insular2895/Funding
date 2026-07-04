---
venue: bybit
accessed_at: 2026-07-04
research_status: preliminary_official_map
live_france_status: product_specific_not_yet_verified
---

# Venue Research — Bybit

## Official sources

- Instruments: https://bybit-exchange.github.io/docs/v5/market/instrument
- Funding history: https://bybit-exchange.github.io/docs/v5/market/history-fund-rate
- Demo trading: https://bybit-exchange.github.io/docs/v5/demo
- Rate limits: https://bybit-exchange.github.io/docs/v5/rate-limit
- Orders: https://bybit-exchange.github.io/docs/v5/order/create-order
- Funding calculation: https://www.bybit.com/en/help-center/article/Funding-fee-calculation
- Bybit EU AMF record: https://protectepargne.amf-france.org/acteurs-listes-blanches/psanpsca/bybit-eu-gmbh

## Capabilities

| Capability | Status | Notes |
|---|---|---|
| Spot / linear perpetual | verified | V5 categories expose both |
| Funding history / schedule | verified | Interval comes from instrument info |
| Predicted funding | partial | Exact semantics and horizon need endpoint-level validation |
| Open interest / order book | verified | Public V5 market APIs |
| Fees | verified | User/account endpoint; tier-dependent |
| Margin / liquidation | verified | Unified-account semantics require explicit mapping |
| Testnet / demo | verified | Demo is incomplete; public data remains mainnet |
| Rate limits | verified | IP and UID rolling windows |
| Filters/tick/step | verified | Instrument fields can change; pagination required |
| IOC / reduce-only | verified | Market orders may be converted to IOC limits |

## Limitations and risks

- Demo does not support every API and is not a realistic liquidity venue.
- Instrument limits can change on a schedule and during volatility.
- The current Bybit EU MiCA record lists crypto-asset services; it does not by
  itself prove that perpetual derivatives are available to a French resident.
- Historical funding pagination and data coverage need measured verification.

## Normalization

Retain product category, funding interval in minutes, linear/inverse type, unified
account mode, price/quantity scales, limit changes, rate-limit headers, and raw
order conversion details.

## Adapter decisions

- Separate mainnet public data, demo private execution, and any future live account.
- Capability tests must prove IOC and partial-fill behavior.
- Never infer derivative eligibility from the Bybit EU brand alone.

## Open validation

- Exact Bybit EU derivative product and API availability in France.
- Predicted-funding field semantics.
- Demo/mainnet differences in margin, fills, and liquidation.
