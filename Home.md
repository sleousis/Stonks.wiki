# Stonks

Stonks is a research and trading system for stocks, crypto, commodities and bonds.
It collects market data into a local database, tests trading strategies hard before trusting them, and runs a daily "tick" that trades the approved ones.
Trading is simulated by default; an Alpaca paper account is opt-in.

```mermaid
flowchart LR
  C[Collect<br/>market data] --> R[Research<br/>backtest + lab]
  R --> A[Approve<br/>shadow, go-live, promote]
  A --> T[Trade<br/>daily tick per portfolio]
  T --> W[Watch<br/>health, P&L, alerts]
  W -. learn .-> R
```

| Stage | What happens | Main command |
|-------|--------------|--------------|
| Collect | Pull prices and fundamentals into the lake | `stonks ingest prices` |
| Research | Tune a strategy and run survival tests | `stonks lab run` |
| Approve | Register in shadow, pass go-live, a human promotes | `stonks golive check`, `stonks registry promote` |
| Trade | Score, build each portfolio, apply risk limits, place orders | `stonks tick` |
| Watch | Check freshness, P&L and alerts | `stonks health`, `stonks pnl`, `stonks report` |

The built-in scheduler runs the daily loop for you. See [Scheduling and Backups](Scheduling-and-Backups).

## Pages

**Start**
- [Getting Started](Getting-Started)
- [How It Works](How-It-Works)

**Concepts**
- [Architecture](Architecture)
- [Data and Storage](Data-and-Storage)
- [Strategies](Strategies) and [Book Strategies](Book-Strategies)
- [Lab and Validation](Lab-and-Validation)
- [Backtesting](Backtesting)
- [Accounts and Modes](Accounts-and-Modes)

**Using Stonks**
- [Strategy Studio](Strategy-Studio)
- [Trading Tick](Trading-Tick)
- [Risk and Go-Live](Risk-and-Go-Live)
- [Operations](Operations)
- [Scheduling and Backups](Scheduling-and-Backups)
- [Deploy](Deploy)
- [API and MCP](API-and-MCP)
- [Web Console](Web-Console)

**Reference**
- [API Reference](API-Reference) (interactive: [Swagger UI](https://sleousis.github.io/Stonks/rest.html))
- [MCP Tools](MCP-Tools)
- [Configuration](Configuration)
- [Testing and CI](Testing-and-CI)
- [Roadmap](Roadmap)
- [Glossary](Glossary)
- [Credits](Credits)
