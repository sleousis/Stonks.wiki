# Glossary

```mermaid
flowchart LR
  BAR[bar] --> LAKE[lake] --> LAB[lab] --> SH[shadow] --> AC[active] --> TICK[tick]
```

| Term | Meaning |
|------|---------|
| Active | Registry status of a strategy the tick trades. |
| Asset class | `equity`, `crypto`, `commodity` or `bond`. |
| Backtest | Replaying history to see how a strategy would have done. |
| Bar | One period of prices: open, high, low, close, volume. |
| Basis point (bps) | 0.01%. |
| CAGR | Compound annual growth rate. |
| Client id | Deterministic order id `<as_of>:<strategy>:<ticker>:<side>`. |
| Drawdown | How far value has fallen below its previous peak. |
| Drift | A change in data behavior between train and live or validation periods. |
| Dry run | A tick that ranks and logs but places no orders. |
| Idempotent | Safe to repeat: running twice gives the same result as once. |
| Ingest | Pulling data from a vendor into the lake. |
| Interval | Bar size: 1m, 5m, 15m, 30m, 1h, 4h, 12h, 1d, 1w. |
| Lake | The DuckDB file with market data (`data/lake.duckdb`). |
| Long-only | Can buy and sell what it holds, never short. |
| Look-ahead | Using data that was not available yet at that time. A bug that fakes good results. |
| MCP | Model Context Protocol; lets AI assistants call tools. |
| MCPT | Monte Carlo permutation test: shuffle bars, check the real result beats most shuffles. |
| OOS | Out-of-sample: data not used for tuning. |
| Paper trading | Trading with fake money at a real broker. |
| Perturbation | Adding small noise to prices to see if results hold. |
| Point-in-time | Using only data that was published by that date. |
| PSI | Population stability index; how much a distribution shifted. |
| Reconcile | Syncing order status and fills from the broker into state. |
| Registry | Where strategies and their status are stored. |
| Risk layer | Rules that clip or drop orders before the broker. |
| Runs test | Checks whether wins and losses cluster more than chance. |
| Seam | An interface where new behavior plugs in. |
| Shadow | Registry status: evaluated each tick on a virtual portfolio, never traded. |
| Sharpe ratio | Average return divided by volatility, annualized. |
| Slippage | Paying a worse price than expected when an order fills. |
| Soft-fail | Log the error, skip that item, keep going. |
| State | The SQLite file with trading records (`data/state.sqlite`). |
| Survival test | A check that tries to break a strategy before it is trusted. |
| Tick | One run of the trading loop, usually daily. |
| Tuner | Searches parameter values for the best score. |
| Universe | The list of tickers a strategy or tick looks at. |
| Upsert | Insert a row, or update it if it already exists. |
| Walk-forward | Tune on the past, test on the next slice, roll forward, repeat. |
