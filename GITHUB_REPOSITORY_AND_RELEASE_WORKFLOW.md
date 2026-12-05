# Private GitHub Repository and Release Workflow

## Repository role
The owner's private 3LINE repository is the canonical version-controlled source for approved project code, architecture documents, schemas, tests, migration tooling, safe configuration templates and release manifests. It is also the controlled intake point for owner-submitted strategy code. External public GitHub repositories are separate source candidates, not trusted deployment origins.

## Required controls
- Private repository with least-privilege access; no shared personal credentials.
- Protected default/release branches and reviewed pull requests for changes to trusted runtime code.
- Pin dependencies and source commits; record checksums and release tags.
- `.gitignore` and secret scanning prevent credentials, local databases, logs, backup archives and build artifacts from accidental commits unless a specific artifact class is deliberately approved.
- `.env.example` contains placeholders only.
- CI validates formatting, static checks, unit tests, schema checks, package manifests and checksum generation.
- No deployment to active VPS directly from an unreviewed branch.

## Owner-commanded transfer to VPS
1. Owner places code/doc changes in the private repository.
2. Owner grants the required repository permission and issues an explicit review/transfer command.
3. Bot inspects the pinned commit and reports changed files, checksums, tests, risks and target paths.
4. Changes are staged in the isolated new VPS user/environment, never silently copied over the active installation.
5. Build and acceptance tests run; failure triggers rollback of the isolated staging release.
6. Owner approves release promotion/cutover.

## Strategy code versus application code
A Pine/MQL5/other strategy source submitted to the repository enters Strategy Ingestion and conversion/backtest workflow. It is not installed as arbitrary application code. Only the Strategy Builder may register accepted strategy versions and IDs in manager banks. Optimizer cannot write bank entries.

## Release package contents
Each release includes source commit, documentation revision, schema/migration version, dependency lockfiles, build/test evidence, checksums, deployment instructions, rollback instructions and a credential-exclusion declaration. Runtime secrets and app sessions are never packaged.
