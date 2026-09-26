# Operations

Run Stonks unattended: schedule the daily jobs, get alerts, read the P&L.

```mermaid
flowchart LR
  S[Scheduler] --> I[22:30 UTC<br/>ingest prices]
  I --> T[22:45 UTC<br/>tick]
  T --> H[23:00 UTC<br/>health --notify]
  H -->|unhealthy| A[Alert<br/>log or webhook]
```

## The daily loop

```bash
uv run stonks ingest prices --tickers AAPL.US,MSFT.US
uv run stonks tick
uv run stonks health --notify
```

- All three are safe to rerun.
- Times are UTC. `tick` defaults `--as-of` to today's UTC date, so run it after the day's bars land.
- Run `uv run stonks db init` once after every upgrade, before the first tick.

## cron (Linux, macOS)

```cron
30 22 * * 1-5  cd /opt/stonks && uv run stonks ingest prices --tickers AAPL.US,MSFT.US >> logs/ingest.log 2>&1
45 22 * * 1-5  cd /opt/stonks && uv run stonks tick >> logs/tick.log 2>&1
0  23 * * 1-5  cd /opt/stonks && uv run stonks health --notify >> logs/health.log 2>&1
```

- Start with `cd` so `.env` is found.
- Use the full path to `uv` if cron cannot find it.
- Keep the host clock in UTC, or set `CRON_TZ=UTC`.

## Windows Task Scheduler

`C:\stonks\daily.cmd`:

```bat
@echo off
cd /d C:\stonks
uv run stonks ingest prices --tickers AAPL.US,MSFT.US >> logs\ingest.log 2>&1
uv run stonks tick >> logs\tick.log 2>&1
uv run stonks health --notify >> logs\health.log 2>&1
```

```bat
schtasks /Create /TN "Stonks\Daily" /TR "C:\stonks\daily.cmd" /SC WEEKLY /D MON,TUE,WED,THU,FRI /ST 23:30 /F
schtasks /Run /TN "Stonks\Daily"
```

`/ST` is local time. Pick the local time for 22:30 UTC.

## Health

`stonks health` exits 0 when healthy, 1 when not. Settings under `[production.health]`.

| Check | Fails when |
|-------|------------|
| `freshness:<ticker>` | Latest daily bar older than `max_bar_age_days` (4) |
| `stuck_ticks` | A tick `running` longer than `stuck_tick_minutes` (60) |
| `stuck_ingest_runs` | An ingest `running` longer than `stuck_ingest_minutes` (180) |
| `ingest_failures` | An ingest ended in `error` in the last `ingest_failure_lookback_hours` (24) |

Tickers come from `--tickers` or `[production].universe`.

## P&L

```bash
uv run stonks pnl                        # real portfolio, from the start
uv run stonks pnl --since 2026-09-01     # show only recent rows
uv run stonks pnl --strategy <id>        # a shadow strategy's virtual P&L
```

Columns: `date`, `value`, `change`, `daily`, `cumulative`, `drawdown`. Cumulative and drawdown are always measured from the start.

## HTML report

```bash
uv run stonks report                               # writes data/reports/report.html
uv run stonks report --strategy <id> --since 2026-08-01 --out my.html
```

Equity curve, drawdown, positions, orders and fills, survival verdicts, shadow P&L and drift, in one file.

## Alerts

Configure under `[notify]`. Put the webhook URL in `.env` because it usually contains a token.

```toml
[notify]
backends = ["log", "webhook"]
min_level = "warning"
```

```dotenv
STONKS_NOTIFY_WEBHOOK_URL=https://hooks.slack.com/services/...
```

| From | Level | When |
|------|-------|------|
| `tick` | error | The tick raised |
| `tick` | warning | Status `partial`, or the broker rejected orders |
| `health --notify` | error | Any check failed |

The webhook gets JSON with a one-line `text` field, so Slack and Mattermost show it as is. A failing webhook is logged and never breaks the tick.

Logs are JSON lines (structlog), one event per line. `jq` reads them well.
