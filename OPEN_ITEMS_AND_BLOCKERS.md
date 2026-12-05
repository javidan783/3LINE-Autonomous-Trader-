# Open Items and Implementation Blockers

These items remain genuinely unresolved and must not be guessed. Work independent of a blocker may proceed in an isolated environment.

| ID | Open item / missing evidence | Required closure |
|---|---|---|
| B-001 | Authoritative complete 3LINE source and checksum | Source file, version, SHA-256 and owner confirmation |
| B-002 | Reference candle fixtures and expected line/signal outputs | Golden fixtures and parity evidence |
| B-003 | Exact entry/exit, candle timing, stop/target semantics | Approved strategy specification and parity tests |
| B-004 | Complete current Bale button/callback inventory and migration mapping | Read-only source inventory and approved callback map |
| B-005 | Exchange/broker and instrument allowlist | Owner-approved providers, markets and symbols |
| B-006 | Verified historical API endpoints, pagination, retention and rate limits | API tests and coverage report |
| B-007 | Numeric per-trade/daily/portfolio risk limits | Owner-approved risk table; do not confuse manager allocation with per-trade risk |
| B-008 | Optimizer objective weights, improvement threshold and stop conditions | Owner-approved measurable criteria |
| B-009 | Strategy promotion, best-ID selection and scanner tie-break policy | Owner-approved ranking/activation policy |
| B-010 | Backup frequency, retention, destination-specific artifact policy, encryption/key custody | Approved policy and successful restore drill |
| B-011 | Exact physical GitHub repository tree and runtime directory map | Approved tree and artifact mapping |
| B-012 | Baseline backtest reports/datasets/settings | Reproducible baseline artifacts |
| B-013 | Arbitrage universe boundaries and multi-symbol/triangular execution model | Approved universe and execution model |
| B-014 | Futures leverage, margin mode, liquidation and exposure rules | Owner-approved Futures risk policy |
| B-015 | Partial fills, cancel/replace and exchange outage edge cases | Execution acceptance scenarios |
| B-016 | Whether AI may autonomously create new language/platform converters | Explicit owner authorization boundary and sandbox policy |
| B-017 | Native iOS technology, signing, distribution and app-to-VPS authentication | Approved implementation and release plan |
| B-018 | Final backtest acceptance thresholds and meaning of the owner-defined evaluation metric | Owner-approved metric definitions and thresholds |

## Closed decisions — do not reopen without owner change
- Four Bale main-menu entries and no independent manager-builder button.
- Manual/Automatic only; no Semi-Auto.
- Manager timeframe mapping, 14/28/56 allocation and 2% reserve.
- One active trade per manager across all symbols, enforced atomically.
- Nine dedicated manager banks and Strategy Builder ownership of IDs/registration.
- Multi-source strategy ingestion including GitHub, Pine and MQL5.
- Optimizer cannot create IDs, write to banks or place orders.
- Four backup destinations and absolute exclusion of credentials from backups.
- Provider-specific credential rotation and new owner authentication after migration.
- Automatic OFF and Live disabled by default after restore/deploy.
- Isolated new deployment before any replacement of the currently active VPS/Bale system.

## Source-of-truth blocker
The mathematical 3LINE formula must not be invented. Until the authoritative source and expected outputs are committed, signal parity and full strategy correctness remain BLOCKED.
