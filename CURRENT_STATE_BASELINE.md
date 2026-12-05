# Current State Baseline — VPS Snapshot

This records the last known state from prior project inspection. It is not a claim that the VPS is unchanged today. Verify only when a specific implementation or migration step requires a fresh check.

## Environment
- OS: Ubuntu 26.04 LTS
- Host label: `srv-tc2boiyy`
- Linux user: `3line`
- Project root: `/home/3line/3LINE`
- Python executable: `/usr/bin/python3.14`
- systemd unit: `3line-bale.service`
- ExecStart: `/usr/bin/python3.14 -u /home/3line/3LINE/02_CORE/communication/bale_bot.py`

## Known paths
- `02_CORE/communication/bale_bot.py`
- `02_CORE/communication/bale_ui.py`
- `02_CORE/managers/manager_base.py`
- `02_CORE/managers/small_manager.py`
- `02_CORE/managers/mid_manager.py`
- `02_CORE/managers/large_manager.py`
- `02_CORE/market_data/market_data_manager.py`
- `02_CORE/storage/3line_core.sqlite3`
- `02_CORE/ai_engine/family_banks/{small,mid,large}/registry.json`
- `02_CORE/ai_engine/workspace/{small,mid,large}`
- `03_MANAGERS/{SMALL,MID,LARGE}`
- `05_BACKTEST/{SMALL,MID,LARGE}`

## Known implementation observations
- `ManagerBase.process_market_data` requires valid symbol/timeframe, a line calculator, READY status, `candle_completeness_verified=True`, and at least `BASE_LENGTH` candles.
- It returns GREEN/RED state; BUY/SELL are emitted on color transition.
- SMALL: `BASE_LENGTH=9`, `SIGNAL_TTL_SECONDS=60`, `LINE_THICKNESS=1`.
- MID: `BASE_LENGTH=45`, `SIGNAL_TTL_SECONDS=300`, `LINE_THICKNESS=2`.
- LARGE: `BASE_LENGTH=495`, `SIGNAL_TTL_SECONDS=900`, `LINE_THICKNESS=4`.
- These managers were observed as line-color state managers, not complete trading managers.
- Manager family registry files were reported empty at the last inspection.
- SQLite tables observed: `market_trades`, `market_candles`, `market_sync_state`, `manager_line_states`.
- MarketDatabase operations included connect, initialize, save_candle UPSERT, get_latest_candles, insert_trades, get_trades, set_sync_state, get_sync_state.
- Market adapter identified as `TabdealMarketDataManager`; base URL `https://api1.tabdeal.org`; exchange id `tabdeal`; TF support reported as `1m/5m/15m/1h/4h`.
- Recent trade retrieval was limited to 1000 records.
- Historical kline endpoint and candle completeness were not verified.
- `get_signal_ready_candles()` was reported to return NOT_READY intentionally.
- Private account connection and trading enablement were reported false; auto mode disabled; manual mode signal-only.
- A local VPS backup was reported at `/home/3line/3LINE_BACKUP_20261204_172718/`. It is on the same VPS, not offsite.

## Backtest baseline
A previous baseline test was said to exist, but its exact report, dataset, parameters, and run artifact are not included in this documentation package. Do not fabricate or overwrite those results. Import the original artifacts and checksum them before comparison.

## Status vocabulary
- DISCOVERED: file/object exists.
- IMPLEMENTED: functional code exists.
- VERIFIED: behavior checked against evidence.
- TESTED: named test passed.
- ACCEPTED: owner approved.
- DEPLOYED: running in designated environment.
These statuses are not interchangeable.
