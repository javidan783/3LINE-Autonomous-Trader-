# Database and Persistence Specification

## Existing database
Known path: `02_CORE/storage/3line_core.sqlite3`.
Known tables: `market_trades`, `market_candles`, `market_sync_state`, `manager_line_states`.
Do not create a replacement database before schema inspection and migration approval.

## Logical data domains
### Central operational store
- exchange/instrument metadata;
- normalized candles and sync cursors;
- signals/proposals and risk decisions;
- orders, fills, positions and trade ledger;
- manager locks/state;
- backtest run metadata and report references;
- audit events and migration history.

### Dedicated manager banks
Each manager's bank stores:
- strategy registry;
- immutable strategy versions;
- parameter sets;
- optimization candidates;
- training/validation/OOS provenance;
- active-version pointer per strategy key;
- approval and activation history.

## Keys and isolation
Strategy key: `exchange + market_type + symbol + reference_timeframe + logic_id`.
A strategy key must include the manager identity or enforce a deterministic manager mapping so two managers cannot collide. Supporting TFs are not part of strategy identity.
Manager bank access is scoped by manager id and tested against cross-manager access.

## Transactions and consistency
- Financial values use decimal-safe representation.
- Timestamps are UTC.
- Foreign keys and uniqueness constraints enforce integrity.
- Multi-step order/lock operations use transactions.
- Writes are atomic; no partially written registry files.
- Strategy versions are immutable; active pointer changes are atomic and audited.
- Every schema change has versioned migration and recovery plan.

## SQLite requirements if retained
Enable foreign keys; use a suitable journal mode and busy timeout; keep write transactions short; avoid concurrent long writes; use SQLite online backup API or equivalent consistent snapshot; run `integrity_check` and `foreign_key_check` after restore.

## Minimum logical entities
`instruments`, `candles`, `market_sync_state`, `manager_state`, `manager_locks`, `strategy_versions`, `strategy_parameters`, `signals`, `trade_proposals`, `risk_decisions`, `orders`, `fills`, `positions`, `trade_ledger`, `backtest_runs`, `backtest_metrics`, `optimization_candidates`, `audit_events`, `schema_migrations`.
This is a logical model, not an instruction to create tables before mapping existing schema.
