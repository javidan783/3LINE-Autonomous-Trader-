# Isolated Build, Validation and Cutover Runbook

## Phase A — freeze and inventory
- Do not modify or delete the currently running VPS/Bale deployment.
- Create/verify a recoverable backup of the current system.
- Inventory all current source files, Bale buttons/callbacks, service definitions, database schema, bank registries, configuration (redacted) and runtime dependencies.
- Map existing useful components to target modules; reuse healthy components rather than creating duplicates.

## Phase B — repository construction
- Create the private GitHub repository tree from the approved documentation package.
- Add source, docs, schemas, tests, safe templates and CI configuration.
- Verify no credentials, raw tokens or unencrypted production secrets are present.
- Record commit SHA and SHA-256 manifest.

## Phase C — isolated VPS build
- Create a new least-privilege VPS user and isolated project directory/service identity.
- Restore only approved non-secret artifacts from the repository/package.
- Do not share the old database or write to the old service paths during initial build.
- Configure credentials independently through the new VPS console when the owner is ready.
- Keep Automatic OFF and Live disabled.

## Phase D — validation
- Build and run unit/integration tests.
- Verify Bale four-entry menu and all callback mappings.
- Verify Manual sends signals only and never sends orders.
- Verify Automatic OFF blocks all new orders at the backend.
- Verify manager mapping, allocations, nine-bank isolation and atomic one-trade lock.
- Verify source ingestion/conversion and strategy lifecycle ownership.
- Verify backtest data quality, reproducibility, fees/slippage and no look-ahead.
- Verify backup creation and restore to a separate test target.
- Verify mobile app authentication, permissions and offline backup behavior when implemented.
- Run simulation and demo acceptance; no live orders.

## Phase E — cutover decision
- Produce a test report with commit, environment, commands, results and evidence.
- Reconcile balances, positions and orders before enabling any execution.
- Owner reviews and explicitly approves cutover.
- Keep old VPS deployment and rollback backup until the new deployment passes the agreed observation window.
- Only then may the owner authorize retirement of the old installation.

## Failure behavior
Any critical failure blocks cutover. The old VPS/Bale service remains untouched. Roll back only the isolated new deployment; do not attempt unapproved repair on the production system.
