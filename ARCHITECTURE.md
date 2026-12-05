# Target Logical Architecture

## Layers
1. Presentation: Bale UI and future iPhone app; neither contains trading authority.
2. Application: commands, queries, owner authorization and orchestration.
3. Domain: manager identity, strategy contracts, allocation, risk and state machines.
4. Services: exchange selection, strategy ingestion/conversion, strategy builder/banks, market data, backtest, optimizer, scanner, risk and execution.
5. Persistence: operational DB, nine manager banks, market history, immutable strategy versions, audit/report store and backup manifests.
6. Infrastructure: exchange/broker adapters, GitHub integration, Google Drive/mobile backup adapters, scheduler, logging and deployment.

## Component ownership
| Component | Owns | Must not own |
|---|---|---|
| Exchange Machine | exchange/market/symbol/reference-TF selection and public market-rule discovery | strategy registration or orders |
| Strategy Ingestion | Pine/MQL5/other source intake, public GitHub discovery, private-repo review, license/provenance, parsing and conversion adapters | bank registration or orders |
| Strategy Builder | canonical strategy creation, validation orchestration, unique IDs and immutable bank registration | broker order submission |
| Market Data | ingestion, normalization, completeness and quality | strategy decisions |
| Backtest | reproducible historical simulation and trade ledger | production state mutation |
| Optimizer | ML/GA candidate generation, repair and evaluation | bank writes, ID creation, orders, open-position changes |
| Scanner | opportunity ranking using manager's bank | order submission |
| Manager | manager identity, timeframe and bank isolation | bypassing risk or atomic lock |
| Risk | approve/reject, sizing and limits | broker transport |
| Execution | order lifecycle, owner mode enforcement and position reconciliation | strategy optimization |
| Bale / iPhone app | UI, owner commands, status and recovery orchestration | direct DB/broker access or bypassing backend policy |
| Backup service | consistent snapshots, manifests, checksums and restore validation | copying secrets into backup destinations |

## Strategy-bank topology
Three reference-timeframe managers × three market types = nine isolated banks: 5m Spot/Futures/Arbitrage; 15m Spot/Futures/Arbitrage; 60m Spot/Futures/Arbitrage. Each manager reads/writes only its own bank. Only Strategy Builder creates IDs and appends accepted versions.

## Manager identities and capital
SMALL: 5m reference, 1m/15m support, 14%. MID: 15m reference, 5m/60m support, 28%. LARGE: 60m reference, 15m/240m support, 56%. Reserve: 2%. Each manager has at most one active trade across all symbols.

## Runtime and deployment
The private GitHub repository is canonical for approved application source/docs/schemas/tests/release manifests and controlled owner-submitted strategy intake. Public GitHub repositories are external strategy candidates only. Google Drive and iPhone app/local storage provide additional encrypted backup destinations. VPS is runtime. Build and test a clean isolated new deployment first; existing Bale service and data remain untouched until owner-approved cutover. No document alone authorizes VPS changes.
