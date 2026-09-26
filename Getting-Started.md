# Getting Started

From a fresh clone to a dry-run trade in a few minutes.

```mermaid
flowchart LR
  I[Install] --> K[Set API key] --> D[db init] --> G[Ingest] --> L[Lab run] --> T[Dry-run tick]
```

## 1. Install

You need Python 3.12+ and [uv](https://docs.astral.sh/uv/) (a fast Python package manager).

```bash
pipx install uv
git clone https://github.com/sleousis/Stonks.git
cd Stonks
uv sync
```

## 2. Add your data key

```bash
cp .env.example .env
```

Edit `.env` and set `EODHD_API_KEY=...` (get one at eodhd.com).
The free tier gives daily prices for about one year. No key? Use `--source yahoo` on ingest commands.

## 3. Create the databases

```bash
uv run stonks db init     # creates data/lake.duckdb and data/state.sqlite
uv run stonks db info     # lists tables and row counts
```

## 4. Collect some prices

```bash
uv run stonks ingest prices --tickers AAPL.US,MSFT.US,SPY.US --since 2025-10-01
```

## 5. Test a strategy in the lab

There is no separate `backtest` command. `stonks lab run` tunes, backtests and validates in one go.

```bash
uv run stonks lab run momentum \
  --tickers AAPL.US,MSFT.US,SPY.US \
  --start 2025-10-01 --end 2026-09-01 \
  --tests oos,period_stability
```

You get the best parameters, a table of survival tests, and a `pass` or `fail` verdict.
Add `--register` to save a passing strategy in `shadow` status.

## 6. Dry-run a tick

```bash
uv run stonks registry list
uv run stonks registry promote <id>      # shadow -> active, your decision
uv run stonks tick --dry-run --tickers AAPL.US,MSFT.US,SPY.US
```

`--dry-run` ranks and logs but places no orders and writes no snapshots.

## Next

- [How It Works](How-It-Works) for the big picture.
- [Strategies](Strategies) for the full list you can pass to `lab run`.
- [Operations](Operations) to schedule the daily loop.
