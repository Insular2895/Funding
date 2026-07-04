---
venue: okx
accessed_at: 2026-07-04
research_status: preliminary_official_map
live_france_status: product_specific_not_yet_verified
---

# Venue Research — OKX

## Official sources

- API v5: https://www.okx.com/docs-v5/en/
- Funding mechanism EEA: https://www.okx.com/cs/help/funding-fee-mechanism-eea
- Funding FAQ: https://www.okx.com/en-gb/help/funding-fees-for-perpetual-contracts-faq
- Order-book guidance: https://www.okx.com/docs-v5/trick_en/

## Capabilities

| Capability | Status | Notes |
|---|---|---|
| Spot / linear perpetual | verified | `SPOT` and `SWAP` instrument types |
| Funding history / schedule | verified | Public funding endpoints and variable intervals |
| Predicted funding | partial | Current/next semantics require payload validation |
| Open interest / order book | verified | REST and multiple WebSocket depths |
| Fees | verified | Account fee endpoint; signs and tiers need careful mapping |
| Margin / liquidation | verified | Multiple account and margin modes |
| Demo | verified | `x-simulated-trading: 1`; some functions unavailable |
| Rate limits | verified | Endpoint, user, instrument, and fill-ratio rules |
| Filters/tick/step | verified | Instrument fields and upcoming changes |
| IOC / reduce-only | verified | Includes optimal-limit IOC for derivatives |

## Limitations and risks

- EU users may require regional domains.
- Account mode changes quantity and margin semantics.
- Premium order-book channels may require authentication and VIP levels.
- Documentation warns that product availability can be customer-specific.

## Normalization

Retain `instType`, `instId`, `ctVal`, `ctType`, settlement currency, account mode,
margin mode, fee sign, tick changes, price bands, order-book channel, and source
domain.

## Adapter decisions

- Regional domain is explicit configuration, never inferred.
- Contract quantities are normalized using current instrument metadata.
- Demo certification remains separate from live-data paper certification.

## Open validation

- Exact EEA/French perpetual access and operating entity.
- Funding history coverage and next-rate semantics.
- Which order-book depth is economically available to a low-cost account.
