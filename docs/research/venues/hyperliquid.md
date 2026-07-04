---
venue: hyperliquid
accessed_at: 2026-07-04
research_status: preliminary_official_map
live_france_status: not_yet_verified
---

# Venue Research — Hyperliquid

## Official sources

- API: https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api
- Info endpoint: https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/info-endpoint
- Funding: https://hyperliquid.gitbook.io/hyperliquid-docs/trading/funding
- Order book: https://hyperliquid.gitbook.io/hyperliquid-docs/hypercore/order-book
- Fees: https://hyperliquid.gitbook.io/hyperliquid-docs/trading/fees
- Margin/liquidation: https://hyperliquid.gitbook.io/hyperliquid-docs/trading/margining
- Rate limits: https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/rate-limits-and-user-limits
- Historical data: https://hyperliquid.gitbook.io/hyperliquid-docs/historical-data

## Capabilities

| Capability | Status | Notes |
|---|---|---|
| Spot / linear perpetual | verified | HyperCore exposes both; pair compatibility must be checked |
| Funding history / schedule | verified | Hourly payment with venue-specific formula |
| Predicted funding | not_yet_verified | Candidate endpoint must be validated |
| Open interest / order book | verified | Info API and native L1 book |
| Fees | verified | Rolling-volume and account-specific |
| Margin / liquidation | verified | Cross/isolated, tiers, backstop, and ADL |
| Testnet | verified | Separate testnet API |
| Rate limits | verified | IP, WebSocket, address, and volume-linked rules |
| Filters/tick/step | partial | Asset metadata and significant-figure rules need exact mapping |
| IOC / reduce-only | verified | Native order options |

## Limitations and risks

- Historical S3 data may be missing and incurs requester-pays transfer cost.
- Spot symbols and perpetual asset identifiers are not a simple universal pair.
- Oracle, on-chain settlement, address signing, backstop liquidation, and
  volume-linked rate limits differ materially from CEX behavior.
- French legal/product eligibility is not established by this technical research.

## Normalization

Retain oracle price, mark price, impact prices, hourly funding, asset IDs, address,
block/transaction identity, order count per level, margin tier, ADL state, and raw
signed-action result.

## Adapter decisions

- Treat as a distinct on-chain adapter family, not a Binance-like REST clone.
- Do not hide oracle or block semantics behind generic timestamps.
- Historical data quality must be measured before any five-year claim.

## Open validation

- Exact spot/perp pair universe suitable for same-venue cash-and-carry.
- Predicted funding support and horizon.
- Legal and tax treatment for French use.
