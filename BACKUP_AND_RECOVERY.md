# Backup and Recovery

## Goal
Restore the complete 3LINE project and its operational state to a clean replacement VPS without restoring any old password, token, API key, private key or active app session. A restored backup never grants authentication or trading permission by itself.

## Four owner-selected backup destinations
1. **Private GitHub repository:** canonical approved source code, documentation, schemas, migration scripts, safe configuration templates, release manifests and checksums. Permitted non-secret strategy sources/registries may be versioned. Never commit credentials or unencrypted production secrets. Operational snapshots should use a deliberately designed encrypted artifact/release mechanism, not casual commits of database files.
2. **Personal Google Drive:** encrypted backup packages and manifests, protected by owner account security.
3. **iPhone application backup area:** encrypted backup catalog/packages and owner-authorized restore/migration controls.
4. **iPhone local storage:** encrypted offline recovery copy for periods without VPS/network access.

These destinations need not contain identical artifact classes. The backup manifest declares which components are included/excluded, source release/commit, schema version, UTC timestamp, checksums, encryption format and restore prerequisites.

## Backup scope
- source commit/release manifest and documentation;
- operational database and schema/migration version;
- nine manager strategy banks and immutable strategy versions;
- original strategy source, canonical converted source, source provenance and validation reports;
- market history needed for reproducibility, subject to size/retention policy;
- trade/order/fill/position ledger, manager state and lock state snapshots;
- scanner, backtest, optimizer reports and audit records;
- non-secret configuration, service definitions and UI/backend version metadata.

## Absolute exclusions
No passwords, Bale tokens, exchange API keys/secrets, SSH credentials, private keys, app session tokens, recovery codes or other authentication secrets are backed up to GitHub, Google Drive, the app or iPhone storage. The `.env.example` contains placeholders only.

## Consistency and integrity
Use consistent database snapshots (SQLite online backup API or equivalent), schema versioning, SHA-256 manifests, database integrity/foreign-key checks and encrypted packages before leaving the VPS. Verify every copy after upload/download. A same-VPS copy is not disaster recovery. Backup must not race with writes or produce a mismatched DB/filesystem snapshot.

## Restore and migration workflow
1. Select a known backup and verify manifest, checksum, encryption and release identity.
2. Restore into a clean isolated VPS user/environment; never overwrite the active installation during initial restore.
3. Verify DB integrity, schema, record counts, manager-bank isolation, strategy IDs/versions, source release and artifact completeness.
4. Restore non-secret configuration only. Old passwords, tokens, API keys and app sessions are absent.
5. Keep Automatic OFF and Live permission absent.
6. Owner authenticates to the new VPS using the configured VPS account login and enters/redefines new service credentials through the secure console.
7. Regenerate Bale token at Bale and enter the new token; verify the old Bale token is rejected. Rotate/revoke each other credential at its own provider and verify independently.
8. Re-authenticate the mobile app and issue new revocable app/backend sessions; never reuse restored sessions.
9. Reconcile real exchange balances, open positions, open orders, protective orders and local DB state before any new order permission.
10. Run read-only smoke tests, simulation and demo validation. Keep Automatic OFF until owner explicitly enables it.
11. Owner approves cutover. Keep the old deployment and at least one prior known-good backup until acceptance and rollback window completion.

## Recovery acceptance
A restore is not accepted until checksums, DB integrity, schema migration, strategy-bank counts, service health, Bale authorization, app authorization, provider connections, order/position/balance reconciliation, Automatic-OFF enforcement, demo tests and rollback are evidenced. Do not delete the prior known-good backup before a newer backup passes a restore drill.
