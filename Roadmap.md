# Roadmap

A short status summary (September 2026). The source of truth is [docs/roadmap.md](https://github.com/sleousis/Stonks/blob/main/docs/roadmap.md) in the repo.

```mermaid
flowchart LR
  A[1-8 Foundations<br/>done] --> B[9 Book-driven<br/>improvements]
  B --> C[11 Console follow-ups]
  C --> D[12 Production readiness]
  D --> E[13 Trader UX]
  E --> F[14 Hosting]
  F --> G[15 Accounts and modes]
  G --> H[16 Shorts]
  H --> I[17 Options]
```

| Phase | Goal | Status |
|-------|------|--------|
| 1 to 8 | Trustworthy numbers, paper broker, better strategies and data, reporting, API, MCP, console, Studio, neurotrader888 ports, book research, splits and dividends in backtests | Done, except Playwright end-to-end tests (now 13.14) |
| 9. Book-driven improvements | Trade ledger and metrics, trial ledger and stats, parallel lab, portfolio construction, registries, governance, selection-bias gates, walk-forward, benchmarks, incubation go-live, book strategies | Waves 1, 2 and 4 mostly done; Wave 3 partly (risk rules not configurable yet, no circuit breaker or TCA); Wave 5 not started |
| 11. Console follow-ups | Go-live route, rejection reasons, richer results, register-if-passes, docs refresh | Done except parts of 11.6 |
| 12. Production readiness | Calendars, scheduler, dead-man switch, backups, data quality, packaging, security, releases, runbooks | Mostly done. Open: kill switch, soak test, HTTP metrics, source fallback wiring, more runbooks |
| 13. Trader-ready UX | Login, wizard, live updates, charts, tear sheets, analytics, journal, exports | PWA, command palette, in-app help, accessibility and locale done; the rest planned |
| 14. Hosting | One VM, Compose, Tailscale, deploy pipeline, off-site backups, monitoring | Done except lab offload |
| 15. Accounts and modes | Users, portfolios, subscriptions, broker connections, notify/paper/auto, signals and push | Data model, connections and notification backend done; per-portfolio books, signal pushes, login and per-user tokens not wired yet |
| 16. Short selling | Negative positions, borrow costs, short risk rules | Planned |
| 17. Options | Chains, Greeks, option backtests and strategies | Planned |

What works today, and what is still "not wired yet", is marked on each page of this wiki.
