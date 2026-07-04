---
venue: kraken
accessed_at: 2026-07-04
research_status: preliminary_official_map
live_france_status: product_specific_not_yet_verified
---

# Venue Research — Kraken

## Official sources

- API center: https://docs.kraken.com/
- Futures order book: https://docs.kraken.com/api/docs/futures-api/websocket/book/
- Futures analytics/funding: https://docs.kraken.com/api/docs/futures-api/charts/market-analytics
- Position events: https://docs.kraken.com/api/docs/futures-api/history/get-position-events
- AMF record: https://protectepargne.amf-france.org/acteurs-listes-blanches/psanpsca

## Capabilities

| Capability | Status | Notes |
|---|---|---|
| Spot / perpetual | verified | Separate Spot and Futures API families |
| Same-entity/same-account pairing | not_yet_verified | Legal entity and transfer topology may differ |
| Funding history | verified | Futures analytics includes funding |
| Predicted funding | not_yet_verified | No assumption from analytics |
| Open interest / order book | verified | Analytics and Futures WebSocket |
| Fees | partial | Current account/product schedule needs exact source |
| Margin / liquidation | partial | Futures product rules require deeper research |
| Demo/testnet | not_yet_verified | Must verify current EEA-compatible environment |
| Rate limits | partial | API-family rules require endpoint map |
| Filters/tick/step | partial | Instrument endpoint mapping remains |
| IOC / reduce-only | not_yet_verified | Exact Futures order semantics remain |

## Limitations and risks

- Spot and derivatives may involve different APIs, accounts, and legal entities.
- The AMF crypto-asset listing does not prove French access to derivatives.
- Kraken US futures documentation is not evidence for an EEA account.
- Adapter value depends on a viable same-venue operational hedge.

## Normalization

Retain API family, product ID, contract type, account/legal entity, sequence ID,
funding analytics interval, funding-realization position events, and exact amount
units.

## Adapter decisions

- Keep Kraken `research_only` until same-venue operational feasibility is proved.
- Do not combine US and EEA product documentation.
- Separate spot and futures credentials/transfers in capability modeling.

## Open validation

- EEA/French perpetual availability.
- Account transfer and collateral model.
- Test environment, fee endpoint, filters, IOC, reduce-only, and liquidation data.
