# Trading Tick

A tick is one run of the trading loop, normally once a day after the close. Each tick is a fresh process; all state is in the databases.

```mermaid
sequenceDiagram
  participant C as stonks tick
  participant B as Broker
  participant R as Ranker
  participant S as Winning strategy
  participant K as Risk layer
  participant DB as State
  opt broker is Alpaca
    C->>B: reconcile open orders and fills
  end
  C->>B: read portfolio (Alpaca) or load last snapshot
  C->>R: rank active strategies x universe
  R-->>C: picks sorted by expected return
  C->>S: decide(picks, portfolio, prices)
  S-->>C: proposed orders
  C->>K: clip or drop orders
  K-->>C: allowed orders
  C->>B: place sells, then buys
  C->>DB: orders, fills, portfolio snapshot
  C->>C: evaluate shadow strategies
```

## Steps

1. **Reconcile** (Alpaca only): sync order statuses and fills from the broker, then read the portfolio from the account. The simulated broker loads the last snapshot instead (the first tick starts with `initial_cash`).
2. **Rank**: every active strategy scores every universe ticker. Scores above `threshold` are sorted, best first.
3. **Decide**: the strategy with the top pick decides, using its own picks. Buys priced off stale closes (older than `max_price_staleness_days`) are dropped.
4. **Risk limits**: the risk layer clips or drops orders. See [Risk and Go-Live](Risk-and-Go-Live).
5. **Place**: sells first, then buys re-checked against the post-sell portfolio. A failed sell never funds a buy.
6. **Snapshot**: cash, positions and value are saved to `portfolio_snapshots`.
7. **Shadow**: shadow strategies run on their own virtual portfolios.

## Commands

```bash
uv run stonks tick                              # trade today (UTC)
uv run stonks tick --dry-run                    # rank and log, no orders, no snapshots
uv run stonks tick --as-of 2026-09-25 --dry-run # inspect a past day
uv run stonks tick --tickers AAPL.US,MSFT.US    # override [production].universe
uv run stonks tick --asset-class crypto         # only crypto tickers of the universe
```

A real (non-dry-run) tick for a date before the latest snapshot is refused.

## Exits when nothing ranks

If no pick clears the threshold but you hold positions, the strategy that owns them still runs `decide` with no picks. That is how momentum drop-outs and regime risk-off exits happen. A flat book with no picks is a `noop`.

## Idempotent order ids

Each order's `client_id` is `<as_of>:<strategy_id>:<ticker>:<side>`. Rerunning a crashed tick for the same day produces the same ids, and orders already recorded are skipped. Safe to rerun.

## Shadow mode

Strategies in `shadow` are ranked each tick but never traded. Each gets a virtual portfolio seeded with `initial_cash`. Results go to `shadow_decisions` and `shadow_portfolio_snapshots`. Compare with `stonks pnl --strategy <id>`. Turn off with `[production] shadow_enabled = false`.

## Brokers

| `[brokers] kind` | What happens |
|------------------|--------------|
| `simulated` (default) | Fills in memory at the latest close, using `[backtest.costs]`. No keys needed. |
| `alpaca` (opt-in) | Sends orders to Alpaca. Paper account by default. Keys from `ALPACA_API_KEY` and `ALPACA_SECRET_KEY` in env only. |

With Alpaca, each order is saved as `pending` before it is sent, so a crash never loses a submitted order. Fills are booked only through reconciliation.

Real money needs both `paper = false` and `allow_live = true` under `[brokers.alpaca]`. Both default to safe values.

## Tick status

`ok`, `partial` (some order failed at the broker), `error` (the tick raised), or `noop`. Errors and partials send an alert. See [Operations](Operations).
