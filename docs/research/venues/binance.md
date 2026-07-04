---
venue: binance
accessed_at: 2026-07-04
research_status: preliminary_official_map
live_france_status: not_eligible_on_current_evidence
---

# Venue Research — Binance

## Scope

Reference venue for historical data, replay, and paper. Binance is not presumed to
be a French live venue. The AMF records Binance France's former PSAN registration
as expired on 2026-07-02 after the MiCA transition.

## Official sources

- Developer portal: https://developers.binance.com/en/docs/introduction
- USD-M product: https://developers.binance.com/en/docs/products/derivatives-trading-usds-futures/Introduction
- Funding history: https://developers.binance.com/legacy-docs/derivatives/usds-margined-futures/market-data/rest-api/Get-Funding-Rate-History
- Funding adjustments: https://developers.binance.com/legacy-docs/derivatives/usds-margined-futures/market-data/rest-api/Get-Funding-Rate-Info
- Spot REST/rate limits: https://developers.binance.com/en/docs/products/spot/rest-api
- AMF registration history: https://www.amf-france.org/fr/espace-professionnels/fintech/mes-relations-avec-lamf/prestataires-de-services-sur-actifs-numeriques-psan/obtenir-un-enregistrement-un-agrement-psan

## Capabilities

| Capability | Status | Notes |
|---|---|---|
| Spot / linear perpetual | verified | Separate Spot and USD-M APIs |
| Funding history / schedule | verified | Rate history plus interval/cap/floor adjustments |
| Predicted funding | partial | Do not equate mark-price fields with a guaranteed settled rate |
| Open interest / order book | verified | Public market-data families |
| Fees | verified | Account/symbol-specific; never use a static global default |
| Margin / liquidation | verified | Position and leverage-bracket data available |
| Testnet/demo | partial | Product-specific support must be rechecked |
| Rate limits | verified | Weighted, endpoint/product-specific |
| Filters/tick/step | verified | Exchange information and spot filters |
| IOC / reduce-only | verified | Futures order API; spot semantics differ |

## Limitations and risks

- Current docs are being migrated; some precise endpoints still resolve to legacy
  pages.
- User history endpoints have retention limits.
- Regional product access is not inferred from public API availability.
- Binance France's expired registration does not establish future status for other
  Binance entities.

## Normalization

Retain funding time, mark price, interval adjustments, rate caps/floors, symbol
filters, leverage bracket, ADL fields, request-weight headers, and raw payloads.

## Adapter decisions

- First adapter for data/replay/paper only.
- Live execution defaults disabled.
- Funding schedule and symbol filters are runtime venue rules.
- Unknown execution status after server errors triggers reconciliation, not blind
  retry.

## Open validation

- Current French access to the exact spot and USD-M products.
- Representative non-production environment for both legs.
- Current user-specific fee and margin endpoints in the new docs portal.
