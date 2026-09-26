# Risk and Go-Live

Two guards stand between a strategy and real orders: the risk layer on every tick, and the go-live check before a human promotes.

```mermaid
flowchart LR
  LAB[lab run passes] --> SH[shadow<br/>virtual trading]
  SH --> GL{golive check}
  GL -->|PASS| H[Human runs<br/>registry promote]
  GL -->|FAIL| SH
  H --> AC[active]
  AC --> RL[risk layer<br/>every tick]
  RL --> BR[Broker]
```

## Risk layer

Sits between `strategy.decide` and the broker. Configured under `[production.risk]`.

| Setting | Default | Effect |
|---------|---------|--------|
| `enabled` | `true` | `false` passes orders through untouched |
| `max_open_positions` | unlimited | Drops a buy that would open one position too many |
| `max_weight_per_ticker` | `1.0` | Clips buys so one ticker stays under this share of portfolio value |
| `max_weight_per_asset_class` | none | For example `crypto = 0.2`; clips buys per class |
| `cash_buffer_fraction` | `0.0` | Keeps this share of value in cash |
| `min_order_notional` | `0.0` | Drops buys smaller than this amount |

- Sells are never blocked, only clipped to what you hold.
- Weights use portfolio value before the tick's orders.
- Shadow strategies go through the same policy.
- Clipped or dropped orders are listed in the tick summary under `risk_adjustments`.

```toml
[production.risk]
max_open_positions = 10
max_weight_per_ticker = 0.25
cash_buffer_fraction = 0.05

[production.risk.max_weight_per_asset_class]
crypto = 0.2
```

## Go-live check

`stonks golive check <id>` judges a strategy's paper period (its shadow P&L while `shadow`, the real simulated or paper book once `active`).

```bash
uv run stonks golive check <id>
uv run stonks golive check <id> --since 2026-08-01
```

| Check | Default limit (`[golive]`) |
|-------|---------------------------|
| status | must be `shadow` or `active` |
| `min_days` | 20 days with a snapshot |
| `max_drawdown` | no fall deeper than 15% |
| `max_drift` | paper return within 0.10 (10 points) of what the OOS backtest expected |
| `min_trades` | at least 5 filled trades |
| survival | every stored survival report passed |

Missing data fails a check. Exit code is 1 when any check fails.

## Promotion is always human

- The lab only registers in `shadow`.
- The go-live check only reports; it never changes status.
- `stonks registry promote <id>` (or the Studio "enable" toggle) is the only way to `active`.
- MCP write tools need `confirm: true` and cannot turn on live trading.

```bash
uv run stonks registry list --status shadow
uv run stonks registry show <id>
uv run stonks registry promote <id>
uv run stonks registry retire <id>
```
