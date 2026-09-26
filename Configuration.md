# Configuration

Settings come from `config/default.toml`, then environment variables. Secrets come only from the environment (or `.env`).

```mermaid
flowchart LR
  D[Code defaults] --> T[config/default.toml] --> E[Env vars and .env]
  E --> S[Settings]
```

Later wins. Commands load `.env` from the working directory, so run them from the repo root.

## Sections

| Section | Controls | Key settings (default) |
|---------|----------|------------------------|
| `[lake]` | Market data file | `path` (`data/lake.duckdb`) |
| `[state]` | Trading records file | `path` (`data/state.sqlite`) |
| `[registry]` | Strategy artifacts | `artifacts_dir` (`data/artifacts`) |
| `[logging]` | Log level | `level` (`INFO`) |
| `[production]` | The tick | `universe` (`[]`), `threshold` (0.0), `initial_cash` (10000), `max_price_staleness_days` (7), `shadow_enabled` (true) |
| `[production.risk]` | Risk layer | `enabled`, `max_open_positions`, `max_weight_per_ticker` (1.0), `cash_buffer_fraction` (0), `min_order_notional` (0) |
| `[production.risk.max_weight_per_asset_class]` | Caps per class | e.g. `crypto = 0.2` |
| `[production.health]` | Health thresholds | `max_bar_age_days` (4), `stuck_tick_minutes` (60), `stuck_ingest_minutes` (180), `ingest_failure_lookback_hours` (24) |
| `[backtest.costs]` | Trading costs (lab and simulated tick) | `impact_bps` (0), `max_impact_bps` (500) |
| `[backtest.costs.default]` | Fallback costs | `fee_flat`, `half_spread_bps`, `fee_bps` (all 0) |
| `[backtest.costs.asset_classes.<class>]` | Costs per asset class | same keys |
| `[lab.walk_forward]` | Walk-forward defaults | `n_splits` (4), `test_days`, `train_days`, `anchored` (false), `metric` (sharpe), `min_positive_share` (0.5), `min_mean_score` (0) |
| `[notify]` | Alerts | `backends` (`["log"]`), `min_level` (warning) |
| `[notify.webhook]` | Webhook | `timeout_seconds` (5) |
| `[sources.eodhd]` | EODHD client | `base_url`, `timeout_seconds` (30), `max_retries` (3) |
| `[sources.yahoo]` | Yahoo client | `timeout_seconds` (30), `max_retries` (3), `min_request_interval_seconds` (0.5) |
| `[brokers]` | Which broker the tick uses | `kind` (`simulated` or `alpaca`) |
| `[brokers.alpaca]` | Alpaca | `paper` (true), `allow_live` (false), `max_retries` (3) |
| `[api]` | REST server | `host` (127.0.0.1), `port` (8000), `ui_origin`, `open_reads_on_loopback` (true), `allowed_hosts`, `max_concurrent_jobs` (2), `ui_dist`, `allow_code_strategies` (false) |
| `[golive]` | Go-live limits | `min_days` (20), `max_drawdown` (0.15), `max_drift` (0.10), `min_trades` (5), `require_all_survival_passed` (true) |
| `[mcp]` | MCP client | `api_url`, `timeout_seconds` (30), `max_wait_seconds` (600) |

The legacy `[production] slippage_bps` and `fee_per_trade` are used only when `[backtest.costs]` is missing from the TOML. The shipped `default.toml` has that section, so they are ignored.

## Environment variables

| Variable | Purpose |
|----------|---------|
| `EODHD_API_KEY` | EODHD data key |
| `ALPACA_API_KEY`, `ALPACA_SECRET_KEY` | Alpaca keys (rejected if put in TOML) |
| `STONKS_API_TOKEN` | Bearer token for the API and MCP (rejected if put in TOML) |
| `STONKS_NOTIFY_WEBHOOK_URL` | Alert webhook URL |
| `STONKS_DATA_DIR` | Moves lake, state and artifacts under one folder |
| `STONKS_LOG_LEVEL` | Overrides `[logging].level` |
| `STONKS_ALLOW_DESTRUCTIVE_MIGRATIONS` | `1` lets `db init` run a migration that drops data |
| `STONKS_RUN_LIVE_TESTS` | `1` enables live network tests |

Start from `.env.example`. `.env` is gitignored; never commit secrets.
