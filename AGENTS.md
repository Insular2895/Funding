# Funding Bot - Instructions for coding agents

## Mandatory reading order

Before changing code, strategy behavior, architecture, risk rules, data contracts, or
the roadmap:

1. Read `SPEC.md`, then `ROADMAP.md`.
2. Read the relevant contract under `docs/`.
3. Read `docs/RESEARCH_PLAN.md` and `docs/RESEARCH_SOURCE_MAP.md`.
4. Activate the relevant sections of `docs/RESEARCH_LIBRARY.md`,
   `docs/REFERENCE_READING_BACKLOG.md`, and `docs/research/venues/`.
5. If the local Graphipy vault is available, read:
   - `/Users/insular/Graphipy maxi brain/NEMO.md`
   - `/Users/insular/Graphipy maxi brain/RULES.md`
   - `/Users/insular/Graphipy maxi brain/AGENTS.md`
   - `/Users/insular/Graphipy maxi brain/projects/funding/PROJECT.md`
   - `/Users/insular/Graphipy maxi brain/projects/funding/SOURCE_INDEX.md`

The vault is reference memory, not executable truth. Repository contracts remain
canonical for the current product.

## Research-before-code gate

No behavior-changing implementation starts until the pull request or development
note records:

- the exact question being answered;
- repository contracts and source-map sections reviewed;
- library and reading-backlog sections activated;
- source age classification and applicability review for sources older than five years;
- primary or official sources used when the subject can change;
- facts, assumptions, inferences, and proposed decisions separately;
- expected failure modes, hidden costs, and data limitations;
- the contract files impacted;
- the tests or experiments that could falsify the proposal.

Source leads in the source map or library are not automatically validated.
Verify the exact edition, paper, URL, methodology, and applicability before relying
on them.

## Strategy governance

- Strategy v1 is long spot plus short linear perpetual on one selected venue.
- The strategy core must not know Binance, Bybit, OKX, Hyperliquid, Deribit, or Kraken.
- Venue capabilities, rules, precision, fees, and margin semantics belong to adapters.
- A research result does not modify v1 by itself.
- Any v1 strategy change must update `SPEC.md` first and receive explicit validation.
- Statistical arbitrage and intermarket/lead-lag intelligence are future product
  candidates, not Funding Bot features.
- Do not mix future-product experiments into the v1 runtime or decision engine.
- Keep ML and exploratory analytics offline unless `SPEC.md` is explicitly changed.

## Engineering rules

- Preserve the single deterministic pipeline across backtest, paper-live, and live.
- Preserve no-lookahead, cfg-only thresholds, stable ReasonCodes, replay, and audit.
- Add focused tests for every behavior change.
- Never infer production readiness from a successful backtest.
- Never infer one venue's paper certification from another venue's results.
