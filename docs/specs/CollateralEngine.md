# CollateralEngine

**Statut : contrat cible, non implémenté.** Phase 0/2/6 · Destination proposée : `funding_bot/risk/collateral.py + data/fx.py`.
Le [SPEC](../../SPEC.md) reste canonique ; [contrat adaptateurs](../EXCHANGE_ADAPTER_CONTRACT.md), [contrat stratégique](../STRATEGY_CONTRACT_V1.md) et [index](MODULE_INDEX.md) s'appliquent. Les valeurs non calibrées sont bloquantes pour l'activation correspondante ; les exemples ne sont pas des seuils de production.

## Purpose
Évaluer capital, collatéraux et conversion sans assimiler stablecoins à USD ni rendre les wallets fongibles.
## Responsibilities
Normaliser balances total/available/reserved/locked, FX bid/ask as-of, haircuts admissibles, concentration et depeg, disponibilité réelle selon compte.
## Non-responsibilities
Ne transfère pas automatiquement les fonds, ne valorise pas de façon optimiste un collatéral non reconnu, ne calcule pas seul marge/liquidation.
## Inputs
Account balances avec liabilities, venue collateral schedule et haircuts, approved assets, FX quote source/age, pending reservations, margin wallet scope.
## Outputs
CollateralSnapshot {wallet_key,asset,total,available,reserved,liabilities,fx,eligible_value,quality,source}, conservative equity/available estimates, depeg flags.
## Dependencies
ExchangeAdapter, InstrumentRegistry, FeeEngine, MarginAndLiquidationEngine, CounterpartyRiskEngine, Ledger.
## State
Version des balances, FX, haircut, locked/reserved et transfer status ; réservations atomiques dans ledger ; no release on unknown.
## Algorithms / formulas
Valeur prudente USD d'un actif positif = quantité * FX_bid_usd * (1-haircut) si haircut défini comme décote et admissibilité vérifiée ; liabilities valorisées à FX_ask sans décote favorable. Venue margin credit distinct du capital économique. Available = disponibilité exchange confirmée moins réservations non déjà déduites (éviter double subtraction). Ex. 1000 USDC, FX bid 0,97, haircut 10% -> 873 USD eligible indicative ; pas une règle d'exchange. Depeg = écart observable à référence de parité cfg, stress FX et haircut conjoint, ne pas forcer une ancre 1 USD dans calcul. FX conversions tracées, pas de pooling de compte.
## Invariants
USDT/USDC/USD distincts ; pas de double compte des wallet/positions ; FX, ownership et haircuts point-in-time ; unknown != 0 ; aucune conversion/transfert sans contrat explicite.
## Failure modes
FX gap/depeg, collateral non éligible, balance stale, mismatch de réservations, pending transfer : no entry, réduire risque selon RiskEngine et policy venue.
## Risk interactions
Réduit capital mobilisable et caps, déclenche depeg guard ; position existante n'est pas automatiquement liquidée par indicateur isolé, policy de sécurité explicite.
## Performance requirements
Lookup snapshots local, refresh cfg ; stress hors décision si coûteux ; utiliser valeurs prudentes récentes.
## Metrics
fx_age, collateral_eligible_value, available_vs_reserved, depeg_pct, concentration, haircut_version, wallet_mismatch.
## Persistence
Balance/FX/haircut snapshots, reserve/release events, provenance/version/config_id, liabilities et conversions.
## Configuration
collateral.allowed_assets, fx_source, max_fx_age, haircut_policy, depeg_warn/hard, concentration cap, min buffers ; null bloque live si obligatoire.
## Tests
CO-01 1000*0,97*0,9=873 ; CO-02 depeg/FX missing ; CO-03 liabilities ; CO-04 réservations non dupliquées ; CO-05 wallets non fongibles ; CO-06 transfert inconnu ; CO-07 haircut change as-of.
## Maturity / acceptance
P0 typage/FX ; P2 réservations et fixtures ; P6 règles de collatéral effectives validées par profil.
## Open calibrated parameters
Haircuts exacts, sources FX, buffers, depeg/concentration gates et capital denominator ; cfg-only après validation.
