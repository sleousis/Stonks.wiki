# How It Works

Five stages, each a separate command. All state lives in two local database files, so any step can be rerun.

```mermaid
flowchart LR
  V[(Vendors<br/>EODHD, Yahoo)] -->|ingest| L[(Lake<br/>DuckDB)]
  L --> LAB[Lab<br/>tune, test]
  LAB -->|pass| REG[(Registry<br/>shadow)]
  REG -->|human promotes| ACT[active]
  ACT --> TICK[Daily tick]
  L --> TICK
  TICK --> B[Broker<br/>simulated or Alpaca paper]
  TICK --> S[(State<br/>SQLite)]
  S --> W[health, pnl, report]
```

## 1. Collect

`stonks ingest ...` pulls prices, fundamentals, metadata and macro data from a data source and writes them into the lake. Writes are upserts (insert or update), so rerunning is safe. One bad ticker is logged and skipped. See [Data and Storage](Data-and-Storage).

## 2. Research

`stonks lab run <strategy>` splits history into a train and a validation window. It tunes parameters on train, then runs survival tests (checks that try to break the strategy) on data it has not seen. The verdict is `pass` only if every test passes. See [Lab and Validation](Lab-and-Validation).

## 3. Approve

A passing strategy can be registered. It always lands in `shadow`: it is evaluated every tick on a virtual portfolio but never trades. A human runs `stonks registry promote <id>` to make it `active`. `stonks golive check <id>` helps decide. See [Risk and Go-Live](Risk-and-Go-Live).

## 4. Trade

`stonks tick` runs once a day. Active strategies score every ticker, the top-ranked strategy decides orders, the risk layer clips them, and the broker fills them. The portfolio is snapshotted. See [Trading Tick](Trading-Tick).

## 5. Watch

`stonks health` checks data freshness and stuck runs. `stonks pnl` shows daily profit and loss. `stonks report` writes an HTML report. Alerts go to logs or a webhook. See [Operations](Operations).

## Other ways in

The same services are exposed as a REST API (`stonks serve`) and an MCP server for Claude (`stonks mcp`). A web console is being built. See [API and MCP](API-and-MCP).
