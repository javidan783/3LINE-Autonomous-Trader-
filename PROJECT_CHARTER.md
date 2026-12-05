# Project Charter

## Mission
Deliver a reliable, testable, recoverable 3LINE autonomous trading system with Bale interface and a future iPhone owner application. Build an isolated new version from an approved private GitHub repository, preserve the current working deployment until acceptance, and avoid empty scaffolding or repeated non-executable reviews.

## Delivery outcomes
1. Four-entry Bale menu and preservation/mapping of existing working UI capabilities.
2. Exchange/market selection and manager resolution by reference timeframe.
3. Multi-source strategy ingestion (Pine, MQL5/MT5, other supported sources and private GitHub).
4. Canonical strategy conversion with provenance and semantic validation.
5. Nine isolated manager/market strategy banks with immutable versions.
6. Verified market data and reproducible backtesting.
7. ML/GA optimizer with out-of-sample validation; Strategy Builder owns registration.
8. Scanner, risk and single-owner execution engine with Manual/Automatic modes.
9. Multi-destination backup and tested recovery/migration.
10. Future iPhone app for owner control, monitoring and recovery.
11. Isolated VPS demo acceptance, rollback evidence and owner-approved cutover.

## Delivery gates
G0 Documentation baseline approved and blockers identified.
G1 Private GitHub structure created and package verified.
G2 Existing code/UI/data inventory reconciled.
G3 Isolated deployment built with credentials absent and secrets re-entered securely.
G4 Data and strategy correctness proven.
G5 Backtest/optimizer/scanner accepted.
G6 Risk and execution accepted in simulation.
G7 Bale, backup/restore and iPhone app integration accepted to their implemented scope.
G8 Demo acceptance, recovery and rollback proven.
G9 Owner approves controlled cutover. Live permission remains separate.

## Definition of done
A feature is complete only when source, tests, operational behavior, security, recovery, documentation and acceptance evidence agree. A generated ZIP, successful compilation or created directory is not implementation acceptance. No critical blocker may be concealed.

## Delivery approach
Use the v2 package as historical baseline and this consolidated package as the current target specification. First build the private GitHub repository, then create a clean isolated VPS user/environment, migrate approved source and useful existing components, validate Bale and backend behavior, run simulation/demo tests, and only then request owner approval for cutover. The current VPS/Bale deployment is not to be deleted or overwritten during this process.
