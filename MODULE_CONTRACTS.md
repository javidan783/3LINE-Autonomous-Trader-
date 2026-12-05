# Module Contracts and Event Schemas

Every command/event must carry: `schema_version`, `message_id`, `correlation_id`, `created_at_utc`, `producer`, and an idempotency key where side effects are possible. All IDs are opaque stable identifiers.

## Market data contract — `CandleBatch`
Required: exchange, market_type, symbol, timeframe, candles[], source, received_at_utc, completeness, quality_flags, dataset_version.
Each candle: open_time_utc, close_time_utc, open, high, low, close, volume, quote_volume if available, trade_count if available.
Validation: OHLC consistency, positive prices, nonnegative volume, monotonic timestamps, interval alignment, duplicate detection.

## Strategy contract — `Signal`
Required: manager_id, strategy_key, strategy_version, reference_timeframe, symbol, side, signal_type, signal_time_utc, source_candle_id, line_state_before, line_state_after, evidence, expires_at_utc.
Signal must be reproducible from frozen source and candle dataset.

## Backtest contract — `BacktestRequest`
strategy_key/version, manager_id, symbol, reference_tf, support_tfs, start/end UTC, initial_equity, allocation policy version, fee/spread/slippage model, fill model, dataset version, engine version.

## Backtest result — `BacktestResult`
run_id, request_id, status, provenance, metrics, trade_ledger_ref, warnings, invalidation_reasons, created_at_utc.

## Optimizer candidate — `OptimizationCandidate`
candidate_id, manager_id, strategy_key, parent_version, parameter_set, algorithm, training_period, validation_period, OOS_period, metrics, constraints_passed, validation_status, approval_status, artifact_refs.

## Scanner proposal — `TradeProposal`
proposal_id, manager_id, strategy_key/version, symbol, side, reference_tf, signal_time, proposed_entry, stop/target if defined by approved strategy/risk policy, expiry, evidence.

## Risk response — `RiskDecision`
proposal_id, APPROVE/REJECT, approved_volume, max_loss, checks[], reason_code, expiry, policy_version.

## Execution outcome — `ExecutionEvent`
client_order_id, broker_order_id, position_id, event_type, requested/filled/remaining volume, price, fee, timestamp, broker_status, reconciliation_status.

## Errors
Use stable error code, safe user message, retryable flag, correlation id. Never expose credentials, raw secret-bearing payloads or private account data in logs.
