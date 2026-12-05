# Manager Specification

## Identity, names and configuration
| User-facing name | Stable internal ID | Lower support TF | Reference TF | Higher support TF | Portfolio allocation |
|---|---|---:|---:|---:|---:|
| مدیر تایم‌فریم مرجع ۵ دقیقه | `SMALL` | 1m | 5m | 15m | 14% |
| مدیر تایم‌فریم مرجع ۱۵ دقیقه | `MID` | 5m | 15m | 60m | 28% |
| مدیر تایم‌فریم مرجع ۶۰ دقیقه | `LARGE` | 15m | 60m | 240m (4h) | 56% |
| ذخیره | — | — | — | — | 2% |

The reserve is not a fourth manager. Total portfolio allocation is 100%. Market type (Spot/Futures/Arbitrage) does not multiply these percentages.

## Existing observed constants — preserve until approved
| Manager | BASE_LENGTH | SIGNAL_TTL_SECONDS | LINE_THICKNESS |
|---|---:|---:|---:|
| SMALL | 9 | 60 | 1 |
| MID | 45 | 300 | 2 |
| LARGE | 495 | 900 | 4 |

These values were observed in the existing VPS source; they are not authorization to alter the 3LINE formula or behavior.

## Rules
- Reference TF determines manager identity and the strategy's entry/exit signal timeframe.
- Lower/higher TFs provide supporting data/context and optimization evidence only; they do not generate independent orders.
- All three TFs must have valid data for a complete multi-TF optimization. If one is invalid/missing, mark the optimization incomplete and retain the last valid version.
- Each manager reads/writes only its own bank for the selected market type.
- A manager has no more than one active trade across all symbols and market opportunities. Enforce this with a persistent atomic Execution/DB lock, not UI logic.
- A manager's newly calculated budget is unavailable for a new trade while its prior trade remains open. Do not resize/close the open position because of daily allocation recalculation.
- At 00:00 daily, recalculate total portfolio value using available liquidity, net open-position value, fees and liabilities. Apply 14/28/56/2 to the new-trade budget only.
- A manager remains blocked until its position is fully closed and all associated pending orders/execution requests are resolved.
- Manager state survives process restart through persistent state and broker reconciliation. Local memory reset never implies position closure.
- Manager cannot bypass Risk, Execution, owner authorization or the Automatic kill switch.
- Manager waits when data is invalid or no valid opportunity exists; no forced trading.

## Bank isolation
The manager's bank selector is derived from authenticated manager identity and selected market type, not arbitrary user paths. Cross-manager and cross-market writes are rejected and tested. There are nine banks: 5m/15m/60m × Spot/Futures/Arbitrage. Use the exact term “بانک اختصاصی مدیر تایم‌فریم مرجع”.

## Manager state model
At minimum: DISABLED, INITIALIZING, WAITING_FOR_DATA, NOT_READY, READY, SIGNAL_PENDING, PROPOSAL_SENT, POSITION_ACTIVE, RECONCILIATION_REQUIRED, ERROR.

## Allocation note
14%, 28%, 56% and 2% are approved portfolio allocation shares, not per-trade risk percentages. Per-trade risk and loss limits remain open until explicitly approved.
