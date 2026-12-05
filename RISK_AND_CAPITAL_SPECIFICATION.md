# Risk and Capital Specification

## Capital allocation
SMALL 14%, MID 28%, LARGE 56%, reserve 2%. Total = 100%.
Daily recalculation at midnight. Existing open positions are not resized or closed by allocation recalculation. If account equity or pricing is invalid/stale, do not apply new allocation.

## Total assets
Must account for available cash, net position value, fees and liabilities using consistent valuation currency and timestamps. Unpriced assets must be reported as unvalued; do not silently treat them as zero or valid cash.

## Position sizing
Position size must be computed only after approved risk policy and broker instrument metadata are available. Use correct tick size/value, contract size, lot step, minimum/maximum volume, quote currency conversion, stop distance and fee assumptions.
No numerical per-trade risk percentage is approved in this document. Do not assume a default.

## Required gates
- valid account/equity snapshot;
- fresh bid/ask or approved price;
- valid symbol metadata;
- valid strategy signal/version;
- manager has no active/unresolved trade;
- manager allocation and reserve constraints;
- approved max-loss/exposure/drawdown limits;
- valid stop/target semantics where required;
- broker margin and volume constraints;
- no kill switch or degraded system state.

## Open decisions
Numerical per-trade risk, daily loss limit, max drawdown, max portfolio exposure, reserve use and correlated-instrument exposure require owner approval before automatic execution.
