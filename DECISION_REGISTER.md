# Decision Register

Owner-approved decisions captured through 2026-12-05. New changes require a dated owner-approved entry.

| ID | Decision | Status |
|---|---|---|
| D-001 | Three managers: SMALL, MID, LARGE | APPROVED |
| D-002 | Reference TFs: SMALL 5m, MID 15m, LARGE 60m | APPROVED |
| D-003 | Supporting TFs: SMALL 1m/15m; MID 5m/60m; LARGE 15m/240m | APPROVED |
| D-004 | Capital allocation: SMALL 14%, MID 28%, LARGE 56%, reserve 2% | APPROVED |
| D-005 | At most one active trade per manager across all symbols | APPROVED |
| D-006 | Each manager owns an isolated bank | APPROVED |
| D-007 | Reference TF determines manager and strategy signal identity | APPROVED |
| D-008 | Optimizer cannot place orders, register bank entries or issue strategy IDs | APPROVED |
| D-009 | Backtest horizons: 1w, 1m, 3m, 6m, 1y | APPROVED |
| D-010 | Optimizer uses ML and GA with out-of-sample validation | APPROVED |
| D-011 | Daily allocation recalculation; open positions are not resized/closed by it | APPROVED |
| D-012 | Private GitHub is canonical source for approved source/docs/releases | APPROVED |
| D-013 | Existing VPS remains intact until isolated new version passes and owner approves cutover | APPROVED |
| D-014 | No Live trading without explicit owner authorization | APPROVED |
| D-015 | Reuse healthy existing assets; avoid duplicate engines/banks | APPROVED |
| D-016 | Bale main menu has exactly four approved entries; manager-builder is not separate | APPROVED |
| D-017 | Execution modes are Manual and Automatic only; no Semi-Auto | APPROVED |
| D-018 | Owner can disable Automatic; backend execution engine must enforce deny-new-orders | APPROVED |
| D-019 | Strategy sources include Pine, MQL5/MT5, other supported formats and private GitHub sources | APPROVED |
| D-020 | Strategy Builder alone creates IDs and registers immutable versions in the nine banks | APPROVED |
| D-021 | Four backup destinations: private GitHub, personal Google Drive, iPhone app backup area, iPhone local storage | APPROVED |
| D-022 | No credentials/secrets in any backup destination; credentials are re-entered on new VPS through secure console | APPROVED |
| D-023 | Restore/migration requires new owner authentication and provider-side credential rotation/revocation as applicable | APPROVED |
| D-024 | New release must be built and tested in an isolated new environment before cutover | APPROVED |
| D-025 | Future iPhone app is owner control/monitoring/recovery client, not trading engine | APPROVED |
| D-026 | GitHub has two roles: private 3LINE source-of-truth/intake and external public strategy-source discovery | APPROVED |
| D-027 | GitHub strategy inspection pins commits, checks license/provenance and uses sandboxed untrusted-source handling | APPROVED |
| D-028 | Owner explicitly commands transfer of reviewed private-repository changes to isolated VPS staging | APPROVED |
| D-029 | User-facing manager names are the three reference-timeframe names; SMALL/MID/LARGE may remain internal IDs | APPROVED |
| D-030 | Daily 00:00 portfolio valuation includes liquidity, net open-position value, fees and liabilities; affects new-trade budgets only | APPROVED |
| D-031 | A manager's budget is unavailable for a new trade while its previous trade is open; lock remains until close and pending requests resolve | APPROVED |
| D-032 | All three TF datasets are required for complete multi-TF optimization; otherwise retain last valid version | APPROVED |
| D-033 | Owner may retire/recommend deactivation, but deletion of existing strategies requires owner approval | APPROVED |
| D-034 | On migration, credentials are re-entered; revocation/rotation is provider-specific and independently verified | APPROVED |
| D-035 | Isolated new user/environment is the preferred first deployment; old VPS remains intact until acceptance and owner cutover approval | APPROVED |

## Still open
Exact 3LINE formula/source; exact menu callback contract and existing button inventory; exchange allowlist; numeric risk thresholds; optimizer objective/acceptance thresholds; backup frequency/retention; strategy promotion criteria; scanner tie-break/selection; Futures risk policy; Arbitrage universe boundaries; automatic converter-generation permission; physical repository/runtime layout; iOS implementation and delivery details.
