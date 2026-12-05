# Functional Specification

## 1. Main product areas
The Bale main menu has exactly four entries, in this order:
1. ماشین صرافی‌ساز
2. ماشین استراتژی‌ساز
3. تحلیل و بهینه‌سازی
4. ماشین اجرای معاملات

There is no independent “manager builder” menu. Manager selection, allocation and execution management belong to the execution system. Preserve the existing working exchange-machine UI where compatible with the approved flow.

## 2. Execution modes
**Manual:** validated signals and notifications only. No exchange order submission.

**Automatic:** order submission and trade management are permitted only while the owner has explicitly enabled Automatic mode, the environment is separately authorized, credentials/connections are valid, and all risk and safety gates pass.

There is no Semi-Auto mode in this baseline. Switching Automatic off is an owner-controlled global execution prohibition. The prohibition is enforced in the backend Execution Engine and persisted atomically, not merely represented by a UI toggle. No new orders may be submitted while prohibited. Existing exchange-hosted protective orders are reconciled and handled according to the approved open-order policy; disabling the bot must not silently remove protection.

Live permission is independent from the Automatic toggle. No Live trading without explicit owner authorization after demo acceptance.

## 3. Manager behavior
Each manager has one reference timeframe identity and two supporting timeframes. Supporting timeframes provide context and optimization inputs; they do not independently emit manager orders. Each manager reads only its own strategy bank. One active trade maximum per manager across all symbols, enforced by an atomic backend lock and persistent state.

## 4. Capital allocation
SMALL 14%, MID 28%, LARGE 56%, reserve 2%. Recalculate total asset/equity value at daily midnight using valid available balance, position net value, fees and liabilities. Allocation changes apply to new trades only; existing positions are not resized or closed by recalculation. A manager with an active trade cannot use newly recalculated budget for another trade until its previous trade and related pending execution state are fully closed.

## 5. Strategy lifecycle
Strategy Builder accepts supported code/source formats and GitHub repository/file references, identifies source and license, converts into the project's canonical strategy interface, validates semantic parity and compatibility, and submits candidates to initial backtest. Failed candidates are retained as rejected/inactive evidence and are not deleted. Optimizer does not register strategies or create bank IDs. After optimization and comparative re-backtest acceptance, the candidate returns to Strategy Builder, which assigns a unique ID and appends an immutable version to the correct manager/timeframe/market bank.

## 6. Fail-safe behavior
Stale data, incomplete timeframe inputs, unknown exchange state, failed reconciliation, missing credentials, invalid market constraints or unavailable services must block new orders and display an explicit not-ready state.
