# Market Data and Data Quality Specification

## Supported manager timeframes
SMALL requires 1m, 5m, 15m; MID requires 5m, 15m, 60m; LARGE requires 15m, 60m, 240m. Actual exchange support must be verified per symbol and adapter; do not assume every instrument provides every interval.

## Ingestion pipeline
Exchange adapter → raw response validation → normalized instrument/timeframe mapping → timestamp normalization to UTC → candle validation → duplicate/gap detection → persistent storage → completeness assessment → consumer-ready batch.

## Candle validation
- timestamp aligned to timeframe;
- open/high/low/close positive and OHLC-consistent;
- volume nonnegative;
- no duplicate `(exchange, market, symbol, timeframe, open_time)`;
- order monotonic;
- gaps explicitly represented/reported;
- current unclosed candle marked incomplete;
- source and retrieval timestamp retained.

## Completeness
A candle is complete only when the source confirms closure or a deterministic exchange-time rule proves the interval ended. Wall-clock assumptions without exchange offset handling are insufficient. Incomplete candles cannot satisfy signal readiness unless the frozen strategy explicitly defines intrabar behavior.

## Historical data
Recent trades or a capped recent-candle endpoint are not a substitute for the requested 1w–1y historical dataset. Historical endpoint, pagination, rate limits, retention and symbol history must be verified. Cache must preserve provenance and support offline backtest.

## Sync state
Persist last successfully validated candle, source cursor/page, last attempt, last success, error, retry-after and data version. Retries must be bounded with backoff; repeated failures raise a visible degraded state.

## Existing adapter note
The last known adapter was `TabdealMarketDataManager`, base URL `https://api1.tabdeal.org`, exchange id `tabdeal`, with reported TFs `1m/5m/15m/1h/4h`. Historical kline availability and completeness were not verified. Treat these as baseline observations, not guaranteed current API behavior.
