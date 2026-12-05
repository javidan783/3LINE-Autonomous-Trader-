# Backtest Specification

## Mandatory independent horizons
1 week, 1 month, 3 months, 6 months, 1 year. Each is a separate run with its own start/end, dataset and report.

## Inputs
Manager, strategy key/version, frozen logic checksum, parameter set, symbol, reference/support TFs, dataset version, date range UTC, initial equity, allocation policy, fees, spread, slippage, order fill model, engine version.

## Report fields
- start/end, symbol, manager and TF;
- strategy source checksum and parameter version;
- dataset source/version, candle count, missing intervals and quality;
- initial/final equity and net P/L;
- gross winning P/L and gross losing P/L, each as amount and % of initial equity;
- trade count, wins, losses, win/loss rate;
- profit factor;
- max drawdown amount and percentage;
- average trade duration;
- time in market and percentage of test period;
- fees, spread and slippage;
- open positions at test end, separately identified and not classified as wins/losses;
- trade-by-trade ledger with entry/exit timestamps, prices, size, fees, P/L and exit reason.

## Correctness
- no look-ahead or future candle access;
- candle close semantics match strategy reference;
- no accidental use of incomplete candles;
- fees/slippage included;
- position sizing and contract metadata validated;
- deterministic replay for identical inputs;
- no survivorship bias where instrument universe changes;
- train, validation and OOS periods separated chronologically;
- insufficient data yields INVALID/INCOMPLETE, not a fabricated result.

## Execution model
Document whether signals execute at next candle open, close, bid/ask, or another approved model. Never silently choose a favorable fill. Model partial fills only if data supports them; otherwise disclose limitations.

## Comparison
Only compare runs with equivalent data, costs, date range, initial capital, sizing, engine version and strategy checksum.
