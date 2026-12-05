# Non-negotiable Engineering Rules

## Strategy preservation
- Do not change the mathematical 3LINE logic, signal timing, entry/exit conditions, or parameter defaults without explicit owner approval.
- Porting between environments must preserve semantics; platform-specific differences must be documented and tested.
- If the authoritative source is absent or ambiguous, do not infer or replace the logic.

## Reuse and no duplication
- Inspect and reuse healthy existing modules, databases, registries, and reports.
- No parallel strategy engine, AI engine, manager bank, database, or execution engine without an approved decision.
- Existing staging copies are not production truth unless verified and explicitly designated.
- Never repeat an already completed inspection unless new evidence or a specific unresolved question requires it.

## Safe change
- Back up before modifying sensitive code, configuration, or data.
- Use atomic writes and transactional migrations.
- Do not delete old files, DBs, reports, or release directories before acceptance and owner approval.
- A failed deploy must leave the previous release recoverable.
- Do not run destructive commands as a shortcut.

## Trading safety
- Trading disabled by default.
- Demo and Live permissions are separate.
- Live permission requires explicit owner authorization.
- Scanner and Optimizer cannot call broker order APIs.
- Only Execution may submit/cancel/close orders.
- One active trade per manager across all symbols.

## Truthful reporting
- Never call scaffolding a working feature.
- Never invent performance metrics, historical data availability, API behavior, or test results.
- Distinguish VERIFIED, IMPLEMENTED, TESTED, ACCEPTED, and DEPLOYED.
- Every completion claim must cite evidence: command/test, commit, timestamp, and output.

## Security
- Never request or commit passwords, private keys, exchange secrets, bot tokens, or account credentials.
- Secrets stay outside Git and are injected at runtime.
