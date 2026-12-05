# Security Specification

## Credential separation
No password, Bale bot token, VPS credential, exchange API key/secret, private key, recovery code or app session token may be included in GitHub source control, Google Drive backup, iPhone app backup, local iPhone backup or generated ZIP packages.

Credentials and connections are entered/redefined through the secured VPS console by the owner. Use protected/non-echoing input, restrictive permissions and secret redaction. Never expose secrets in shell history, process arguments, logs, crash reports, screenshots, diagnostics or Bale messages. Prefer a dedicated secret store or root/service-owned files with least-privilege permissions; do not store secrets in source code or ordinary configuration templates.

## Provider-specific rotation and re-authentication
- Authentication is provider-specific. The owner first authenticates to the new VPS account using its configured login method; file/configuration changes require that account's authorization.
- When a Bale bot token is regenerated at Bale, the old Bale token is invalidated by Bale. A new token is entered securely on the VPS and the bot connection is verified.
- Exchange API keys, VPS passwords/SSH keys, app sessions and other service credentials are independent. They must each be rotated/revoked with their issuing provider as applicable. Replacing one token does not automatically invalidate unrelated credentials.
- After migration, do not restore old app/backend sessions. Issue new revocable app/backend sessions after owner re-authentication.
- Record credential identity/rotation status without recording the credential value itself.

## Owner control and execution kill switch
Automatic is OFF by default after deployment/restore. The owner can disable Automatic at any time. The backend Execution Engine enforces a persistent, atomic deny-new-orders control. UI status is not authoritative. No manager, scanner, optimizer, strategy, scheduled job or mobile app may override the owner's prohibition.

When Automatic is disabled, no new trading order may be submitted. Existing exchange-hosted protective orders and open positions must be reconciled under an explicit policy; do not silently cancel protective orders. Live permission is a separate gate and remains absent until explicit owner authorization after demo acceptance.

## Authorization and audit
Separate read-only, configuration, backtest, demo-trading and live-trading permissions. Sensitive commands require authenticated owner identity, authorization scope, anti-replay/idempotency and audit. Record actor, timestamp, action, target, approval reference and result without raw secrets.

## GitHub and untrusted source security
Use least-scope repository access, pinned commits and sandboxed inspection/build/test. Never run arbitrary repository scripts on the production VPS during source review. Protect branch/release permissions and require review for deployment artifacts.

## VPS and application
Use dedicated least-privilege service accounts, firewall/SSH restrictions, secure transport, encrypted backups and redacted logs. Mobile app sessions are revocable; the app cannot directly access DB tables or exchange order APIs. Loss of phone/app must be recoverable by revoking its identity.
