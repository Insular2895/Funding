# Funding — MODULE_INDEX

Date : 2026-12-10. Contrats individuels de la révision multi-venue. Ils détaillent le SPEC, ne sont pas une preuve d'implémentation. Ce sont des responsabilités logiques : peuvent partager des fichiers et ne nécessitent ni microservices ni nouvelles dépendances. Aucun changement de stratégie par rapport au V1 same-venue. Toute contradiction avec SPEC ou convention ouverte bloque le ticket et requiert revue explicite ; ne pas arbitrer silencieusement.

## Modules et phases

| Module | Phase | Rôle | Destination proposée |
|---|---|---|---|
| [ExchangeAdapter](ExchangeAdapter.md) | 0/2/6 | Rendre la stratégie indépendante de l'exchange, sans rendre les règles économiques interchangeables. | `funding_bot/data/adapters/ + execution/adapters/` |
| [CapabilityRegistry](CapabilityRegistry.md) | 0/1/6 | Décider si une combinaison venue/entité/produit/compte est techniquement et juridiquement admissible. | `funding_bot/data/capability_registry.py + config/venues/` |
| [InstrumentRegistry](InstrumentRegistry.md) | 0 | Identifier sans ambiguïté les paires et convertir leurs unités avant toute décision ou ordre. | `funding_bot/data/instrument_registry.py` |
| [FundingEngine](FundingEngine.md) | 0/2/3 | Séparer taux observé, calendrier et paiement réalisé ; quantifier le carry attendu sur horizon explicite. | `funding_bot/features/funding.py + execution/funding_settlement.py` |
| [FeeEngine](FeeEngine.md) | 2/3 | Résoudre les coûts prévisionnels et deltas réels de frais par compte/venue/produit/temps. | `funding_bot/execution/fees.py + data/fee_schedule.py` |
| [CollateralEngine](CollateralEngine.md) | 0/2/6 | Évaluer capital, collatéraux et conversion sans assimiler stablecoins à USD ni rendre les wallets fongibles. | `funding_bot/risk/collateral.py + data/fx.py` |
| [MarginAndLiquidationEngine](MarginAndLiquidationEngine.md) | 2/3/6 | Prévenir sous-marge et liquidation en tenant compte des conventions spécifiques au compte/exchange. | `funding_bot/risk/margin.py` |
| [CounterpartyRiskEngine](CounterpartyRiskEngine.md) | 1/3/6 | Limiter le capital à risque auprès d'une venue/entité/groupe indépendamment du carry. | `funding_bot/risk/counterparty.py` |
| [LiquidityEngine](LiquidityEngine.md) | 1/2/3 | Évaluer taille réellement exécutable et coût de liquidité pour les quatre jambes, sans HFT. | `funding_bot/features/microstructure.py + execution/slippage_model.py` |
| [CrowdingEngine](CrowdingEngine.md) | 1/4/5 | Détecter le risque structurel susceptible de transformer un funding brut élevé en mauvais carry net. | `funding_bot/features/crowding.py + scores/crowding_score.py` |
| [InstrumentLifecycleEngine](InstrumentLifecycleEngine.md) | 1/6 | Prévenir le risque de retrait de cotation, suspension et changement économique/technique sur chaque venue. | `funding_bot/data/instrument_lifecycle.py + risk/lifecycle_guard.py` |
| [HedgeEngine](HedgeEngine.md) | 2/3 | Maintain paired spot/linear-perp exposure, with normalized underlying delta and bounded recovery. | `funding_bot/execution/hedge.py + risk/hedge_guard.py` |
| [FactorValidationEngine](FactorValidationEngine.md) | 4/5 | Déterminer quels facteurs améliorent réellement le carry net ou réduisent les risques, puis écarter les autres. | `funding_bot/research/factors/` |
| [PerformanceEngine](PerformanceEngine.md) | 4/5 | Comparer résultats nets, risque et captation du carry par venue, actif, année, régime, stratégie et configuration. | `funding_bot/research/reporting.py` |
| [BenchmarkProtocol](BenchmarkProtocol.md) | -1/0/2/4/5/6 | Décider KEEP/ADAPT/SKIP à partir de preuves comparables, sans transformer le bot en projet HFT. | `funding_bot/research/benchmarks/ + tests/fixtures/` |

## Composition et frontière de responsabilité

DataSource/ExchangeAdapter -> InstrumentRegistry + CapabilityRegistry + LifecycleEngine -> observations normalisées -> FundingEngine + FeeEngine + CollateralEngine + LiquidityEngine + CrowdingEngine (OFF/SHADOW par défaut) -> MarketFilter (C0) + RiskEngine (MarginAndLiquidation/Counterparty/Hedge guards) -> Opportunity/Allocator -> Broker/Execution -> Ledger/Recorder. Les actual fills, fees, settlement et positions reviennent au cycle suivant/recovery. Le core conserve la décision. PerformanceEngine et FactorValidationEngine lisent les artefacts en offline, produisent des preuves/candidats, ne modifient pas de config live. BenchmarkProtocol contrôle la promotion. Pas de dépendance circulaire runtime : le Broker ne dépend pas d'un score ; FundingEngine projection ne réécrit pas le ledger ; PerformanceEngine n'appelle pas FactorValidationEngine.

## Matrice exigences multi-venues

| Exigence | Contrat principal | Tests |
|---|---|---|
| Funding fréquence/signe/calcul/échéance | FundingEngine | FU-01..09 |
| Frais maker/taker/VIP/discount/rebate | FeeEngine | FE-01..09 |
| Contrats/quantités/multiplicateurs | InstrumentRegistry + HedgeEngine | IR-01..07, HE-01..10 |
| Collatéral USDT/USDC/USD/autres et depeg | CollateralEngine | CO-01..07 |
| Marge cross/isolated et maintenance | MarginAndLiquidationEngine | MA-01..09 |
| Liquidation spécifique | MarginAndLiquidationEngine | MA-01..09 |
| IOC/reduce-only/partial fills/recovery | ExchangeAdapter + HedgeEngine | EA-01..09, HE-01..10 |
| Réglementation pays/entité/compte | CapabilityRegistry | CR-01..07 |
| Risque contrepartie et caps | CounterpartyRiskEngine | CP-01..08 |
| Liquidité/profondeur/slippage | LiquidityEngine | LI-01..08 |
| Godzilla Trap Screener | CrowdingEngine + FactorValidationEngine | CW-01..10, FV-01..10 |
| Godzilla Lifecycle | InstrumentLifecycleEngine | LC-01..10 |
| Alphalens / QuantStats | FactorValidationEngine / PerformanceEngine | FV-01..10, PE-01..09 |
| Nautilus vs SDK, KEEP/SKIP | ExchangeAdapter + BenchmarkProtocol | BP-01..08 |

## Contrats partagés

Toutes les interfaces emploient identité stable venue/entité/compte/instrument/version, timestamps UTC event/received/available, cfg-only, qualité/raison, provenance et unités explicites. Decimal/fixed point pour ordres/compta. No lookahead. Les limites économiques non calibrées sont null et bloquantes si requises. C0 hard-return et reason unique inchangés ; les diagnostics des autres modules ne sont pas concaténés au reason C0. RiskEngine seul arbitre permissions ; restrictions externes ne peuvent pas augmenter l'exposition ni contourner les règles de sécurité. Les sorties légales de sécurité et recovery ne sont pas bloquées par min-hold, absence de signal ou OFF crowding. Un état UNKNOWN n'est jamais un zéro, un ack n'est jamais un fill. Aucune venue présélectionnée.

### ReasonCodes proposés à figer avec SPEC §6.1

Ces codes sont candidats aux extensions enum (ne pas renommer les codes existants) ; mapper sur existants si sémantique identique. Un reason primaire stable par décision hard-return, détails diagnostics structurés à part. 
- VENUE_INELIGIBLE, VENUE_CAPABILITY_STALE, INSTRUMENT_MAPPING_INVALID, INSTRUMENT_METADATA_STALE
- FUNDING_SCHEDULE_UNKNOWN, FUNDING_SETTLEMENT_CONFLICT, FUNDING_OBSERVATION_STALE
- FEE_SCHEDULE_UNKNOWN, FEE_RECONCILIATION_MISMATCH, COLLATERAL_FX_UNKNOWN, COLLATERAL_DEPEG, COLLATERAL_INELIGIBLE
- MARGIN_STATE_UNKNOWN, MARGIN_MODE_MISMATCH, LIQUIDATION_DISTANCE_LOW, CAP_VENUE_EXPOSURE_REACHED, CAP_ENTITY_EXPOSURE_REACHED, CAP_GROUP_EXPOSURE_REACHED
- BOOK_STALE, DEPTH_INSUFFICIENT, CROWDING_DATA_MISSING, CROWDING_REDUCE, CROWDING_BLOCK
- LIFECYCLE_CHANGE_PENDING, LIFECYCLE_DELIST_PENDING, LIFECYCLE_SUSPENDED, LIFECYCLE_UNKNOWN
- HEDGE_DELTA_MISMATCH, EXEC_ORDER_STATE_UNKNOWN, HEDGE_REPAIR_REQUIRED, RESEARCH_POLICY_NOT_APPROVED
- REPORT_DATA_INVALID, BENCHMARK_INCONCLUSIVE (offline only)
- OPS_FEE_ASSET_REPLENISH, OPS_FEE_ASSET_SKIPPED (legacy OPS_BNB aliases scoped Binance).

## Dossier d'admission par exchange (obligatoire avant intégration réelle)

Un profil par venue/entité/produit/compte et version. Fichier d'évidence à créer lors de la sélection, pas d'affirmation que les candidats sont autorisés aujourd'hui. Pour chacun : liens docs officielles avec date/portée, mapping exact endpoints/fields/units/clock, funding sign/schedule/settlement, fee account tier, instrument multiplier/tick/step, FX/haircuts, IM/MM/liquidation formula and tiers, cross/isolated policy, IOC/reduce-only/status/retry behavior, depth data, lifecycle, rights, caps, golden fixtures, missing capabilities, adapter commit/license/SBOM, paper/reconciliation/restart record et approval. Nautilus adapter possible, SDK alternatif, aucun framework forcé. Cas synthétiques au moins deux profils ; validation réelle un profil à la fois. V2 scanner read-only et V3 cross-venue hors implémentation V1.

## État des preuves

Documentation uniquement. Aucun package compilé/installé, aucune campagne marché, aucun benchmark comparatif, aucun ordre, aucun profil live validé. Les identifiants de tests désignent des cas à implémenter et exécuter, pas des résultats. Les exemples numériques sont fixtures proposées. HFTBacktest / ABIDES réservés au projet Hyperliquid ; pas de moteur C++ Godzilla, Notebooker, HeraclesQL, Gryphon, Empyrical en dépendance Funding. D-Tale facultatif local et GS Quant référence.
