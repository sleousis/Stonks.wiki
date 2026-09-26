# Data and Storage

Market data goes into the **lake** (a DuckDB file). Trading records go into **state** (a SQLite file). Both are local files under `data/`.

```mermaid
flowchart LR
  E[EODHD] --> P[IngestPipeline]
  Y[Yahoo Finance] --> P
  P -->|upsert| L[(lake.duckdb<br/>bars, statements,<br/>metadata, macro)]
  P -->|run row| R[ingest_runs]
  L --> X[lab, backtest, tick]
  X --> S[(state.sqlite<br/>strategies, orders,<br/>fills, snapshots)]
```

## Sources

Pick one with `--source eodhd|yahoo` on any ingest command. Default: `eodhd`.

| Source | Needs | Gives |
|--------|-------|-------|
| EODHD | `EODHD_API_KEY` | Daily and intraday (1m, 5m, 1h) bars, fundamentals, metadata, macro. Free tier: daily prices only, about 1 year. |
| Yahoo | nothing | Daily and intraday (1m to 1h) bars, basic profiles. No statements. No commodity or bond tickers. |

DeFi total value locked (TVL) per chain comes from DefiLlama: `stonks ingest tvl --chains ethereum` fills the `defi_tvl` table.

## Ingest commands

```bash
uv run stonks ingest prices --tickers AAPL.US,BTC-USD.CC --since 2025-10-01
uv run stonks ingest prices --exchange US                 # every ticker on an exchange
uv run stonks ingest fundamentals --tickers AAPL.US        # EODHD paid tier
uv run stonks ingest metadata --tickers AAPL.US
uv run stonks ingest intraday --tickers AAPL.US --interval 5m
uv run stonks ingest macro --countries USA,DEU
uv run stonks ingest aggregate --tickers AAPL.US --from 1d --to 1w
uv run stonks ingest all-intervals --tickers AAPL.US
uv run stonks ingest exchanges
```

## How ingest behaves

- **Idempotent** (safe to repeat): rows are upserted by primary key, so a rerun rewrites the same rows.
- **Soft-fail**: one ticker failing is logged and skipped. The `ingest_runs` row counts `tickers_ok` and `tickers_failed`. Status is `ok`, `partial` or `error`.
- **No blanking**: for statements, a missing value in new data never overwrites a stored one.
- **Vendor-neutral**: columns use domain names (`change_pct`, not the vendor key). Every source fills the same tables.

## Lake tables (DuckDB)

| Table | Holds |
|-------|-------|
| `instruments` | One row per ticker: asset class, exchange, currency, sector, ids |
| `bars` | OHLCV at any interval, key `(ticker, timestamp, interval)` |
| `prices` | Read-only view of daily `bars` |
| `income_statement`, `balance_sheet`, `cash_flow_statement` | Company statements, key `(ticker, period_end, frequency)`, with `filing_date` |
| `dividends`, `stock_splits`, `shares_outstanding`, `market_cap_history` | Corporate actions and size |
| `news`, `analyst_ratings`, `insider_transactions`, `esg_snapshots`, ... | Equity metadata |
| `crypto_profiles`, `bond_profiles`, `bond_yield_history`, `commodity_contracts` | Non-equity profiles |
| `macro_indicators` | Country series, key `(country_iso, indicator, observation_date)` |
| `ingest_runs` | One row per ingest run |

## State tables (SQLite)

| Table | Holds |
|-------|-------|
| `strategies` | Registered strategies and status (`active`, `shadow`, `retired`) |
| `survival_reports` | Lab test results per strategy |
| `tick_runs` | One row per tick, with a JSON summary |
| `orders`, `fills` | Orders by idempotent `client_id`, and their fills |
| `portfolio_snapshots` | Cash, positions and value after each tick |
| `shadow_decisions`, `shadow_portfolio_snapshots` | Virtual trades of shadow strategies |
| `jobs` | Background jobs of the API |
| `strategy_drafts` | Strategy Studio drafts |

## Migrations

`stonks db init` applies pending SQL migrations to both files. Run it after every upgrade. It refuses a migration that would drop populated data unless `STONKS_ALLOW_DESTRUCTIVE_MIGRATIONS=1` (back up first).

`stonks db info` lists every table and its row count.
