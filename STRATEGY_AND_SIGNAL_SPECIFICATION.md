# 3LINE Strategy and Signal Specification

## Critical source-of-truth requirement
The exact mathematical formula for the 3LINE indicator/strategy, its parameter defaults, candle indexing, line transitions, signal confirmation and exit behavior must come from the owner's authoritative Pine/source file or explicitly approved reference implementation.

**Do not reconstruct the formula from screenshots, line thickness, color names, or observed signals.** The VPS snapshot confirms only the manager interface/state behavior described below; it does not reveal the full line formula.

## Known manager-facing behavior
The previously inspected `ManagerBase.process_market_data`:
1. validates symbol and timeframe;
2. requires a line calculator;
3. requires manager readiness;
4. requires `candle_completeness_verified=True`;
5. requires candle count >= manager `BASE_LENGTH`;
6. computes/receives line state;
7. emits BUY/SELL only on GREEN/RED color transition.

The exact mapping between colors, transition timing, signal TTL expiry and strategy entry/exit must be checked against the frozen source before being declared final.

## Existing manager constants
| Manager | BASE_LENGTH | SIGNAL_TTL_SECONDS | LINE_THICKNESS |
|---|---:|---:|---:|
| SMALL | 9 | 60 | 1 |
| MID | 45 | 300 | 2 |
| LARGE | 495 | 900 | 4 |

These are observed existing constants, not permission to alter them.

## Required frozen strategy artifact
Before implementing or changing signal code, add:
- authoritative source file(s);
- source platform/version;
- complete input/default parameter list;
- license/ownership information where applicable;
- SHA-256 checksum;
- a reference output dataset with representative candles and expected line/signal outputs;
- approved edge-case examples.

## Required parity tests
- exact same candle input and settings;
- warm-up period behavior;
- first valid output;
- color/line transition;
- signal emitted once per transition;
- repeated same-color candles;
- gap and missing candle;
- incomplete candle;
- timestamp boundary;
- historical/realtime consistency;
- restart/replay consistency.

## Porting rules
Any port between Pine/Python/other execution runtimes must explicitly document indexing, candle-close timing, look-ahead prevention, floating-point/decimal differences, timezone and order timing. A visually similar chart is not proof of semantic parity.

## Blocker
Until the authoritative strategy source and expected outputs are committed, mathematical strategy correctness is BLOCKED. No guessed formula may be substituted.
