# Bale Bot UI Specification

## Main menu — frozen decision
The main menu contains exactly four entries, in this order:
1. ماشین صرافی‌ساز
2. ماشین استراتژی‌ساز
3. تحلیل و بهینه‌سازی
4. ماشین اجرای معاملات

The independent manager-builder button is removed. Manager functions are integrated into the execution machine. Preserve the existing exchange-machine UI that is already working; modify only what is required to implement the approved flow.

## Exchange machine flow
Select exchange → select market type (Spot / Futures / Arbitrage) → select symbol or applicable arbitrage universe → select reference timeframe (5m / 15m / 60m). The reference timeframe determines the execution manager. The selected context is passed to Strategy Builder.

## Strategy Builder area
Display source ingestion status, source type/reference, conversion/validation status, initial backtest status, assigned strategy ID after successful registration, and the relevant manager bank. Sources include Pine Script, MetaTrader 5/MQL5, other supported platforms/languages, and owner-provided private GitHub repository/file references.

## Analysis and optimization area
Expose backtest runs/reports, optimizer requests and progress, candidate comparisons, validation evidence and owner approval gates. Optimizer must not write directly to strategy banks or issue IDs.

## Execution machine area
Expose manager status, selected strategy ID, Manual/Automatic mode, DEMO/LIVE environment, connections, positions/orders, risk state, backup/restore status and audit trail. Owner must be able to disable Automatic mode at any time.

## Interaction and safety contract
Every button maps to a named backend command/query. UI never directly writes DB tables or calls exchange order APIs. Backend state is authoritative. The Automatic OFF command must reach a persistent backend kill/deny control and be acknowledged before UI reports it active. UI timeout must not trigger blind retries. Unknown order/connection state is shown as UNKNOWN/RECONCILIATION_REQUIRED.

## Security
Do not display passwords, API secrets or raw tokens. Sensitive input is entered through the secure VPS console flow, not stored in GitHub, Google Drive backup, the iPhone app or ordinary phone backup. App authentication uses its own revocable identity and must not embed exchange credentials.
