# Testing and CI

Tests are written first, run offline by default, and run on every push.

```mermaid
flowchart LR
  P[push / PR] --> S[uv sync --locked]
  S --> L[ruff check]
  L --> F[ruff format --check]
  F --> T[pytest -n auto]
```

## Run tests

```bash
uv run pytest -n auto                         # everything, in parallel (pytest-xdist)
uv run pytest tests/unit/test_params_spec.py -k "tunable"   # one file, by keyword
uv run ruff check .
uv run ruff format .
```

## Layout

| Folder | What |
|--------|------|
| `tests/unit/` | Fast tests of single pieces |
| `tests/integration/` | Pieces together: lake, lab, tick, CLI, API |
| `tests/integration/app/` | API, services and MCP server |
| `tests/integration/live/` | Real network calls, gated |

## Live tests

- Marked `@pytest.mark.live` and placed under `tests/integration/live/`.
- Skipped unless `STONKS_RUN_LIVE_TESTS=1` (in the shell or `.env`).
- Need real keys: `EODHD_API_KEY`; Alpaca tests also need `ALPACA_API_KEY` and `ALPACA_SECRET_KEY`.
- The EODHD free tier returns an error for fundamentals; those tests skip, not fail.

```bash
STONKS_RUN_LIVE_TESTS=1 uv run pytest -m live
```

## Rules

- **TDD**: write a failing test first, then the code. Every new component ships with tests.
- **Hermetic** (no network): default runs use fake data sources with canned data.
- **Secrets** never land in git.

## CI

GitHub Actions, `.github/workflows/ci.yml`, on pushes to `main` and on pull requests. One `test` job on Ubuntu: install locked deps, lint, format check, `pytest -q -n auto`.
