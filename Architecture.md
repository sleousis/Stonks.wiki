# Architecture

Code lives in `src/stonks/`. Each folder is a block with one job. Blocks talk through small interfaces called seams.

```mermaid
flowchart TB
  subgraph T[Transports]
    CLI[cli.py]
    API[api]
    MCP[mcp]
    WEB[web]
  end
  APP[app<br/>services]
  subgraph D[Domain]
    ING[ingest]
    LAB[lab]
    BT[backtest]
    REG[registry]
    PROD[production]
    EXE[execution]
    STR[strategies]
  end
  STORE[store<br/>DuckDB + SQLite]
  CORE[core<br/>types, params, protocols]
  WEB --> API
  MCP --> API
  API --> APP
  CLI --> APP
  CLI --> D
  APP --> D
  D --> STORE
  D --> CORE
  STORE --> CORE
```

## Blocks

| Block | Owns |
|-------|------|
| `core` | Shared types (Bar, Order, Fill, Portfolio), parameter specs, the protocols. No dependencies. |
| `ingest` | `DataSource` adapters (EODHD, Yahoo) and the pipeline that writes to the lake. |
| `store` | `DuckDBLake` (market data) and `SqliteState` (strategies, orders, runs), plus SQL migrations. |
| `strategies` | `BaseStrategy`, the example strategies, wrappers, and the rule-based strategy. |
| `features` | Optional helpers strategies can reuse (ATR, z-score, extremes, ...). |
| `lab` | Tuners, objectives, survival tests, and the runner that gives a verdict. |
| `registry` | Saves strategies in SQLite plus files under `data/artifacts/<id>/`. |
| `backtest` | Engine, `SimulatedBroker`, cost models, report metrics. |
| `execution` | Order ids, the Alpaca broker, reconciliation. |
| `production` | The tick, ranker, risk layer, shadow mode, health, P&L, go-live gate. |
| `notify` | Alerts to log or webhook. |
| `reporting` | Static HTML report. |
| `app` | Service layer used by the API, MCP and Studio. No business logic lives in a transport. |
| `api` | FastAPI REST server with background jobs. |
| `mcp` | MCP server; a thin client of the REST API. |
| `web` | Angular trader console (in progress). |

## Seams

A seam is an interface. New behavior plugs in behind it without touching the rest.

| Seam | Plug in a new... | Examples today |
|------|------------------|----------------|
| `DataSource` | data vendor | EODHD, Yahoo |
| `Strategy` | trading idea | momentum, quality_value, rule_based |
| `Tuner` | parameter search | grid, random |
| `Objective` | score to optimize | Sharpe, CAGR, final return |
| `SurvivalTest` | robustness check | oos, walk-forward, MCPT, ... |
| `Broker` | place to send orders | SimulatedBroker, AlpacaBroker |
| `CostModel` | fee and slippage model | fixed, per asset class |
| `Notifier` | alert channel | log, webhook |
| `StrategySource` | place strategies are found | examples package, class list, user folder |

## Why seams

- A new strategy never touches tuners or tests; a new test works for every strategy.
- Third-party libraries (alpaca-py, yfinance, scikit-learn) stay behind a seam, so their types never leak.
- Backtest and production share the `Broker` protocol, so strategy code is identical in both.
- Schemas use domain names, not vendor JSON keys, so a new vendor fills the same tables.
