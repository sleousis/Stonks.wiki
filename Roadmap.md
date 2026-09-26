# Roadmap

A short status summary. The plan changes often; the source of truth is [docs/roadmap.md](https://github.com/sleousis/Stonks/blob/main/docs/roadmap.md) on the `feat/roadmap` branch.

```mermaid
flowchart LR
  P1[1 Trust the numbers] --> P2[2 Paper trading]
  P2 --> P3[3 Better strategies]
  P3 --> P4[4 Scale and operate]
  P4 --> P5[5 Trader interfaces]
  P5 --> P6[6 nt888 library]
  P6 --> P7[7 Books]
  P7 --> P8[8 Integration]
```

| Phase | Goal | Status |
|-------|------|--------|
| 1. Trust the numbers | CI, calendar-aware Sharpe, unique order ids, out-of-sample MCPT, better perturbation | Done |
| 2. Paper trading | Alpaca paper broker, reconciliation, risk layer, shadow mode, alerts, health, P&L | Done |
| 3. Better strategies and data | Fundamentals strategy, macro filter, walk-forward, Yahoo source, cost models | Done |
| 4. Scale and operate | HTML report, shared bar cache, go-live gate | Done |
| 5. Trader interfaces | REST API, MCP server, Strategy Studio backend | Done |
| | Angular console, end-to-end UI tests | In progress |
| 6. neurotrader888 library | Indicator, pattern, filter and ML strategy ports | Done |
| | Follow-ups; DeFi TVL indicator | Open; TVL deferred |
| 7. Learn from the books | About 60 trading books, synthesis, build the best ideas | Research started; no synthesis in the repo yet |
| 8. Integration and cleanup | Costs in the tick, new strategies in the catalog, Alpaca crash window | Done |
| | One shared catalog for CLI and API, docs refresh, splits and dividends in backtests | Open |

## Most important open item

Splits and dividends are stored but not used by backtests (8.6). A 10:1 split looks like a 90% loss. Treat backtest results on stocks with splits with care until this lands.
