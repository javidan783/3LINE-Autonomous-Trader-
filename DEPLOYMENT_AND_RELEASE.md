# Deployment and Release Specification

## Source of truth
Private GitHub repository is authoritative. Every VPS release must map to a commit SHA and release identifier.

## Release artifact
Include source revision, dependency lock, build metadata, test report, migration list, configuration schema version and checksum. Do not include secrets or production DB snapshots in ordinary build artifacts.

## Deployment sequence
1. Confirm owner-approved commit/tag.
2. Check working service and create verified backup.
3. Build/test in isolated staging.
4. Validate configuration and migration compatibility.
5. Deploy to a new versioned release directory.
6. Run health and smoke checks with trading disabled.
7. Reconcile database and service state.
8. Switch active release atomically.
9. Monitor logs/health.
10. Enable Demo only after explicit approval.
11. Live remains disabled unless separately authorized.

## Rollback
Previous release must remain intact. Rollback must restore compatible code/config and, where required, a consistent DB snapshot or documented forward recovery. Never downgrade schema blindly.

## GitHub Actions
CI may run lint, unit/integration tests, security scan, build and artifact packaging. Production deployment requires environment protection/approval. CI must never activate Live trading.
