# Observability and Operations

## Health dimensions
- process/service liveness;
- backend readiness;
- exchange/broker connectivity;
- market data freshness/completeness;
- manager readiness and bank version;
- database health and write errors;
- scanner/optimizer last run and status;
- order reconciliation state;
- backup freshness and restore-test status;
- active release/commit SHA.

## Logs
Use structured logs with timestamp UTC, level, component, correlation_id, event and safe details. Redact credentials and sensitive account data. Never log full secret-bearing request/response bodies.

## Alerts
At minimum alert on stale data, repeated API failures, DB errors, manager stuck/not-ready, unresolved order state, failed backup, low disk, service crash, unexpected trading permission change and failed deployment.

## Operational commands
Document exact commands only after deployment layout and service names are approved. Do not place guessed commands in this specification.

## Incident handling
Stop new entries on critical uncertainty. Preserve logs and DB state. Reconcile broker positions before restart/resume. Record incident timeline, cause, impact, mitigation and prevention.
