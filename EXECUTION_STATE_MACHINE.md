# Execution Engine and Order State Machine

## Sole ownership
Execution Engine is the only component permitted to submit, amend, cancel or close broker orders. All other components send proposals/decisions through contracts.

## Manager-wide exclusivity
Each manager may have at most one active trade across all symbols. The lock is manager-scoped, persistent and atomic. It remains held while any order/position is open, partially filled, cancel-pending, close-pending or unknown.

## Preconditions
- trading permission explicitly enabled for selected environment;
- account and broker connection healthy;
- market data valid and fresh;
- strategy version approved;
- proposal not expired;
- RiskDecision approved and not expired;
- volume conforms to broker metadata;
- manager lock acquired;
- no unresolved order/position after broker reconciliation.

## Order states
PROPOSED → RISK_APPROVED → LOCKED → SUBMITTING → ACKNOWLEDGED → PARTIALLY_FILLED / FILLED → CLOSING → CLOSED.
Alternative states: REJECTED, CANCEL_PENDING, CANCELLED, EXPIRED, UNKNOWN, ERROR, RECONCILIATION_REQUIRED.

UNKNOWN is not CLOSED. A timeout does not prove the broker failed to receive the order. Reconcile by client order id before retry.

## Idempotency and reconciliation
Every submit request has stable client_order_id. Repeated request with same id must not create a second order. On restart, query broker open orders/positions and reconcile before accepting new proposals.

## Kill switch
Must stop new entries immediately. Treatment of existing positions is a separate explicit policy; kill switch must not blindly liquidate unless owner-approved behavior specifies it.

## Environment permissions
Application enabled, broker connection, Demo trading and Live trading are separate flags. Live defaults false and requires explicit owner authorization.
