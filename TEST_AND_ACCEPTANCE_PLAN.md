# Test and Acceptance Plan

All results must record commit SHA, environment, test command, timestamp UTC, expected result, actual result and evidence reference.

## Unit tests
- candle validation and timeframe alignment;
- manager identity and TF mapping;
- bank access isolation;
- signal transition and TTL;
- allocation arithmetic;
- position sizing against instrument metadata;
- order state transitions and idempotency;
- optimizer parameter bounds and candidate lifecycle.

## Integration tests
- exchange adapter to normalized store;
- database repositories and migrations;
- Strategy → Manager → Scanner → Risk → Execution contracts;
- Execution ↔ broker adapter in simulation;
- Backtest → Optimizer → manager bank;
- Bale command/query to backend.

## Historical correctness tests
- frozen strategy parity against reference output;
- no look-ahead;
- complete/incomplete candle behavior;
- gap and duplicate handling;
- fee/slippage application;
- reproducible backtest ledger;
- independent 1w/1m/3m/6m/1y runs.

## Safety tests
- Live disabled by default;
- no order without Risk approval;
- no second active trade for same manager across symbols;
- simultaneous requests cannot bypass atomic lock;
- timeout does not create duplicate order;
- UNKNOWN order blocks new manager trade;
- optimizer cannot access order API;
- scanner cannot access order API;
- kill switch blocks new entries.

## Recovery tests
- backup checksum;
- restore to isolated environment;
- database integrity and foreign key checks;
- service restart and state reconciliation;
- rollback to previous release.

## Acceptance gates
No critical failure in data integrity, strategy parity, risk, execution, security, backup or rollback is allowed. A successful build alone is not acceptance. Owner approval is mandatory for final cutover and any trading permission.
