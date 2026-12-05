# Glossary

- **Reference TF:** manager timeframe that determines strategy identity and owns signal generation.
- **Supporting TF:** lower/higher timeframe used as context or optimizer input, not an independent strategy identity.
- **Manager bank:** isolated store of strategy registry, immutable versions, parameters and optimizer candidates for one manager.
- **Strategy version:** immutable snapshot of source logic identity and parameters.
- **Candidate:** optimizer-produced proposed parameter set, not active until validation/approval.
- **OOS:** out-of-sample period not used for training or candidate selection.
- **Signal:** strategy event derived from validated market data.
- **Trade proposal:** scanner output requesting risk evaluation; not an order.
- **Risk decision:** explicit approve/reject result with volume and constraints.
- **Execution:** sole order lifecycle owner.
- **Active trade:** manager trade with any open position or unresolved order/close state.
- **UNKNOWN:** broker order state not yet reconciled; must not be treated as closed.
- **Source of truth:** authoritative location/version used to determine approved code and configuration.
- **Release:** immutable deployable revision tied to a commit and test evidence.
- **Acceptance:** owner-approved confirmation that defined tests and criteria passed.

- **Canonical strategy interface:** platform-neutral runtime contract produced by validated source converters.
- **Strategy provenance:** original source URL/repository, commit, file path, license and checksums.
- **Security generation:** backend authorization epoch used to invalidate prior application sessions after restore or credential rotation.
