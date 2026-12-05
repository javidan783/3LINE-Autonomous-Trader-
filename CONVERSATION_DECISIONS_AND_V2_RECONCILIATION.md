# Owner Decisions and Reconciliation Against Documentation v2

This document records the additional decisions clarified after the v2 package. If an older v2 statement conflicts with this document or the current Decision Register, the newer owner-approved decision controls.

## 1. Product and UI
- Final Bale main menu: four entries, in this exact order: ماشین صرافی‌ساز؛ ماشین استراتژی‌ساز؛ تحلیل و بهینه‌سازی؛ ماشین اجرای معاملات.
- There is no independent manager-builder menu item. Manager functions are integrated into execution management.
- Preserve the existing working exchange-machine UI and its useful behavior; do not redesign it gratuitously. Inventory existing buttons/callbacks before migrating and map each retained control to the final four-menu flow.
- Execution modes: Manual and Automatic only. No Semi-Auto mode.
- Manual: signals and Bale notifications only; no exchange orders.
- Automatic: orders and trade management only when the owner explicitly enables it and all gates pass.
- Owner can disable Automatic at any time. The prohibition is enforced atomically in the backend Execution Engine, not only in Bale or the mobile UI. It blocks new orders. Existing exchange-hosted protective orders must be reconciled and not silently removed.

## 2. Manager and capital decisions
- Reference managers: 5m, 15m and 60m. Their user-facing names are “مدیر تایم‌فریم مرجع ۵ دقیقه”، “مدیر تایم‌فریم مرجع ۱۵ دقیقه”، and “مدیر تایم‌فریم مرجع ۶۰ دقیقه”. Legacy identifiers SMALL/MID/LARGE may remain as stable internal IDs.
- 5m manager: lower 1m, reference 5m, higher 15m, allocation 14%.
- 15m manager: lower 5m, reference 15m, higher 60m, allocation 28%.
- 60m manager: lower 15m, reference 60m, higher 240m (4h), allocation 56%.
- Reserve: 2%. Total: 100%.
- Daily at 00:00, total portfolio value is recalculated, including available cash/liquidity, net value of open positions, fees and liabilities. Allocation changes affect new trades only; existing positions are not resized or closed by the daily allocation recalculation.
- If a manager has an open trade, its newly calculated allocation is unavailable for a new trade until the prior trade is fully closed.
- Each manager may have at most one active trade across all symbols, enforced by a persistent atomic lock in Execution and the database. A new trade remains blocked until the full position is closed and related pending orders/requests are resolved.
- Market type does not multiply the manager's allocation. The 14/28/56/2 split is portfolio-wide, not a separate allocation for every market type.
- Reference TF determines manager identity and entry/exit signal timeframe. Lower and higher TFs are supporting context/optimization evidence and never create independent orders. If any required TF data is invalid or missing, full multi-TF optimization is not declared successful and the last valid version is retained.

## 3. Strategy Builder and source intake
- Strategy Builder is not limited to Pine Script. Inputs include Pine, MQL5/MetaTrader 5, other supported source languages/platforms, public/open-source GitHub repositories and the owner's private GitHub repository.
- For a GitHub source, the owner supplies the repository URL and grants narrowly scoped access. The system pins a commit, inspects relevant files/dependencies, identifies candidate strategy logic and evaluates suitability for the selected exchange, market, symbol and reference timeframe.
- The owner may authorize scanning the whole supplied repository or limit inspection to a file/path. Repository contents are untrusted and must be sandboxed; do not run arbitrary scripts during initial inspection.
- A suitable adapter converts the source into the project's canonical strategy interface. Original source, provenance, license, commit, checksums, converter version and parity evidence are retained.
- Strategy Builder creates the unique ID and registers accepted immutable versions in the correct manager bank. Optimizer only returns validated candidates to Strategy Builder; it never creates IDs or writes to banks.
- Strategy ID includes at least Exchange + Market Type + Symbol + Reference Timeframe + Logic ID.
- Rejected strategies are retained with rejection evidence; they are not deleted merely because they fail in one market or timeframe.
- Deletion of an existing bank strategy requires owner approval. Strategy Builder may recommend retirement/deactivation, but cannot perform owner-authorized deletion itself.

## 4. Strategy lifecycle
1. Strategy Builder selects a compatible candidate from the correct manager bank or processes a newly submitted source.
2. Initial backtest is the gate to Optimizer. A rejected initial candidate does not enter Optimizer; Strategy Builder tries another candidate using the failure feedback.
3. An initially accepted candidate may enter Optimizer (ML and Genetic Algorithm) for parameter optimization, repair, completion or a proposed new strategy version.
4. Every optimized/repaired candidate returns to Backtest for a second, comparative validation against its parent/baseline using equivalent data and cost assumptions.
5. If improvement and acceptance criteria are proven, the candidate returns to Strategy Builder. Strategy Builder assigns the new ID/version and registers it in the correct bank.
6. If it fails, it is not registered as an accepted version; it remains in candidate/rejection history with evidence. Strategy Builder may try another candidate.
7. Scanner ranks valid opportunities using signal quality, expected profitability, risk, strategy validity, liquidity and data quality. Scanner never submits orders.
8. Execution retrieves the selected strategy by its registered ID from the correct bank and applies owner mode, risk, manager lock and exchange constraints.

## 5. Backup, authentication and migration
- Backup locations: private GitHub repository, personal Google Drive, iPhone application backup area and iPhone local storage. Artifact classes may differ by destination; each package has a manifest and integrity checks.
- No passwords, Bale bot tokens, exchange API keys/secrets, private keys, VPS credentials, app session tokens or recovery secrets are stored in any backup destination.
- On a new VPS, owner logs into the VPS account through the normal secure authentication process. Changes to files/configuration require the appropriate owner authorization. New service tokens, passwords and API credentials are entered/redefined through the VPS console using protected, non-echoing input where available.
- Rotation/revocation is service-specific. Replacing the Bale bot token invalidates the old Bale token at Bale; it does not automatically invalidate unrelated VPS passwords, exchange API keys or app sessions. Each credential must be rotated/revoked with its issuing provider and the result verified.
- After restore, old app sessions and backend sessions are not restored. The owner authenticates again and newly issued/revocable app credentials are used.
- New VPS migration is performed in an isolated user/environment. Automatic and Live remain disabled until connection validation, order/position/balance reconciliation, simulation and demo acceptance complete.

## 6. Mobile application
- The future iPhone app is a management, monitoring, backup and recovery client for the VPS-hosted system; it is not the trading engine.
- It can hold encrypted offline backup packages/metadata and initiate owner-authorized restore/migration when network access is available.
- It never stores VPS passwords, Bale tokens, exchange API keys or service secrets. Its own session is separately revocable and re-authenticated after migration.

## 7. Explicitly not inferred
- No numeric risk limits, optimizer objective weights, backtest pass thresholds, scanner tie-break weights, backup schedule/retention, Arbitrage universe boundaries, Futures leverage/margin policy, or automatic converter-generation permission are invented by this document.
- Exact 3LINE math remains blocked until the authoritative source and expected outputs are committed and approved.
- The mobile app's native technology, signing and distribution path remain implementation decisions.
