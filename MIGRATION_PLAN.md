# Migration Plan — Isolated New Deployment

## Governing decision
Build the complete new version in a new isolated VPS user/environment (and, where appropriate, a separate VPS). Do not delete, overwrite, rename or modify the current active `/home/3line/3LINE` deployment or `3line-bale.service` during construction and testing.

## Source environment baseline
Current known runtime: `/home/3line/3LINE`, Linux user `3line`, service `3line-bale.service`, host label `srv-tc2boiyy`. This is a read-only migration source until owner authorizes a separate operation.

## Stages
1. Approve documentation and close blockers that prevent implementation.
2. Create the private GitHub repository layout and upload the approved source/docs package; keep secrets and production runtime data out of Git.
3. Perform read-only inventory and checksums of current VPS files, DB, manager banks, UI buttons and service configuration.
4. Map every existing artifact to target module; preserve working Bale exchange-machine UI and existing valid code/data.
5. Provision a clean isolated user/environment for the new release.
6. Deploy from a pinned Git commit and install dependencies reproducibly.
7. Restore verified data/backups into staging; do not restore credentials.
8. Re-enter credentials via new VPS console; verify provider-side credential rotation/revocation.
9. Run tests with Automatic OFF and Live disabled; then simulation and demo validation.
10. Run full restore/migration drill and verify Bale plus mobile app authorization.
11. Owner reviews evidence and explicitly approves or rejects cutover.
12. If approved, use a documented cutover/rollback plan. Preserve old deployment until new deployment is stable and owner authorizes retirement.

## Abort conditions
Unknown source ownership, missing checksums, failed backup, DB integrity error, missing strategy provenance, unverified signal parity, unresolved orders/positions, missing rollback, unexpected trading permission, credential exposure or failed owner authorization.
