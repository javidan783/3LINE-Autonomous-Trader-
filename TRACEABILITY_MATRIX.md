# Requirements Traceability Matrix

| Requirement | Specification | Implementation owner | Acceptance evidence |
|---|---|---|---|
| Preserve core 3LINE logic | STRATEGY_AND_SIGNAL_SPECIFICATION | Strategy Calculator | Frozen-source parity fixtures |
| Three manager identities | MANAGER_SPECIFICATION | Manager service | TF mapping and isolation tests |
| Allocation 14/28/56/2 | RISK_AND_CAPITAL_SPECIFICATION | Allocation service | Arithmetic and midnight-boundary tests |
| One active trade per manager | EXECUTION_STATE_MACHINE | Execution + DB | Concurrent cross-symbol lock test |
| Dedicated manager banks | DATABASE_SPECIFICATION | Bank repository | Cross-manager isolation tests |
| Historical five-horizon backtest | BACKTEST_SPECIFICATION | Backtest | Five independent report artifacts |
| Genuine ML and GA | OPTIMIZER_SPECIFICATION | Optimizer | Training/evolution logs and OOS evidence |
| Scanner no direct execution | SCANNER_SPECIFICATION | Scanner | Permission/interface test |
| Optimizer no order access | OPTIMIZER_SPECIFICATION | Optimizer | Dependency/security test |
| Bale backend-only control | BALE_UI_SPECIFICATION | UI/API | Contract integration tests |
| GitHub source of truth | DEPLOYMENT_AND_RELEASE | CI/CD | Commit-to-release trace |
| Recoverability | BACKUP_AND_RECOVERY | Operations | Restore drill and rollback evidence |
| Live disabled by default | SECURITY_SPECIFICATION / EXECUTION_STATE_MACHINE | Permission service | Default configuration and negative tests |

No requirement is accepted solely because its document exists. Each row requires implementation and evidence.

| Requirement | Specification | Implementation owner | Acceptance evidence |
|---|---|---|---|
| Multi-source strategy intake and GitHub provenance | STRATEGY_INGESTION_AND_CONVERSION | Strategy Ingestion | Pinned commit, license, sandbox and conversion evidence |
| Private repository release and owner-commanded transfer | GITHUB_REPOSITORY_AND_RELEASE_WORKFLOW | Release/Operations | Commit-to-staging trace and owner approval |
| Four backup destinations without secrets | BACKUP_AND_RECOVERY / SECURITY_SPECIFICATION | Backup service | Manifest, secret scan and restore drill |
| Provider-specific credential rotation | SECURITY_SPECIFICATION | Identity/Operations | Old token rejection and new connection test per provider |
| iPhone offline recovery client | MOBILE_APPLICATION_SPECIFICATION | Mobile/API | Offline backup and authenticated restore tests |
| Isolated deployment and controlled cutover | ISOLATED_BUILD_AND_CUTOVER_RUNBOOK | Release/Operations | Test evidence and explicit owner approval |
