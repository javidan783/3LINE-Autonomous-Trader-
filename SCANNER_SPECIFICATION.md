# Opportunity Scanner Specification

## Responsibility
Find and rank opportunities for each manager using only that manager's approved bank and strategy versions. Scanner does not execute trades and does not modify open positions.

## Inputs
- manager id and reference TF;
- approved active strategy version;
- validated current market data;
- instrument eligibility/liquidity metadata;
- risk-policy availability;
- existing manager position/lock state.

## Ranking dimensions
Only approved, measurable dimensions may be used: signal validity, strategy version validity, expected profitability estimate, risk, liquidity, data quality and proposal freshness. Exact weights and thresholds remain owner decisions.

## Output
TradeProposal with manager, symbol, side, source version, signal timestamp, evidence, expiry and proposed levels only where defined by the frozen strategy or approved risk policy.

## Rules
- A manager with an active or unresolved order/position is not eligible for another proposal.
- Expired proposals must be re-evaluated from current data.
- Scanner cannot bypass risk checks.
- No valid opportunity means WAIT; never force a trade.
- Scanner must expose why an opportunity was rejected or ranked lower.
