# iPhone Application Specification — Target

## Role
The iPhone app is the owner's secure management, monitoring, backup and recovery client for the VPS-hosted 3LINE system. It is not the trading engine and cannot bypass backend permissions.

## Core capabilities
- Secure owner authentication with revocable app identity/session.
- Display system health, managers, selected market/symbol/timeframe, strategy IDs/banks, execution mode, connections, positions, orders, risk state and audit events.
- Display signals, backtest/optimizer reports and backup/restore status.
- Owner command to enable/disable Automatic, subject to backend authorization and explicit backend acknowledgement.
- Browse backup manifests and select among GitHub, Google Drive, app backup area and iPhone local encrypted backup.
- Store encrypted backup packages/recovery artifacts locally for offline availability.
- Initiate owner-authorized restore/migration to a new VPS after network, identity and destination verification.
- Display integrity checks, restore progress, missing credentials and required reconnection steps.

## Security constraints
The app never stores or backs up VPS passwords, Bale tokens, exchange API keys/secrets, private keys, recovery codes or service credentials. Its own app identity is separate and revocable; it is not embedded in backup packages. After VPS migration or restore, the owner re-authenticates and a new app/backend session is issued. Sensitive commands require re-authentication/confirmation as appropriate.

## Offline and recovery behavior
Offline mode may inspect locally stored encrypted backup metadata/content, but cannot trade, access a VPS, validate current exchange state or authenticate a new service connection. A local backup can bootstrap a restore only when network access and owner authorization become available. The app must not silently restore old sessions or service tokens.

## Control behavior
The app's Automatic-OFF action must be sent to the backend Execution Engine and show success only after backend acknowledgement. A timeout is UNKNOWN, not success; the app must not blindly retry a potentially non-idempotent action. The backend remains authoritative.

## Delivery boundary
This document defines target behavior only. It does not imply that a native iOS app, signing pipeline, Apple account configuration, push notifications or App Store/TestFlight release already exists. These require implementation and acceptance evidence.
