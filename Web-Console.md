# Web Console

An Angular trader console is being built (roadmap 5.2). On `feat/roadmap` today, `web/` holds only the API contract (`web/openapi.json`). This page describes the plan.

```mermaid
flowchart LR
  B[Browser or phone] --> UI[Angular console]
  UI -->|typed client from OpenAPI| API[stonks serve]
```

## Planned pages

| Page | Shows |
|------|-------|
| Dashboard | Equity, P&L, drawdown, positions, health |
| Strategies | Status, survival reports, promote or retire with confirmation |
| Lab | Launch backtests and lab runs, live progress, equity curves |
| Strategy Studio | Visual rule builder with live JSON, backtest, lab run, register, enable toggle |
| Data | Coverage, freshness, ingest runs, trigger ingest |
| Orders | Orders and fills |
| Shadow | Shadow vs active comparison |
| Go-live | Gate results per strategy |
| Alerts, Settings | Notifications and configuration view |

## Design goals

- Works on phones: collapsing navigation, stacked tables, touch-sized controls.
- Keyboard-friendly and accessible.
- Dark and light themes.
- No business logic in the UI; everything goes through the REST API.

## Running it (once available)

`stonks serve` already serves a built UI from `[api].ui_dist` (default `web/dist`). The API allows the Angular dev server at `http://localhost:4200` (`[api].ui_origin`).

```bash
export STONKS_API_TOKEN=...
uv run stonks serve        # then open http://127.0.0.1:8000
```

Exact build steps will be added when the console lands.
