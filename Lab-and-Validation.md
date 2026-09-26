# Lab and Validation

The lab decides whether a strategy deserves trust. Most backtests look good by luck; survival tests try to prove that.

```mermaid
flowchart LR
  D[History] --> SP{Split}
  SP -->|train 70%| TU[Tune params]
  TU --> FI[Fit]
  FI --> ST[Survival tests]
  SP -->|validation 30%| ST
  ST --> V{All passed?}
  V -->|yes| P[pass<br/>optional register in shadow]
  V -->|no| F[fail]
```

## Steps

1. **Split**: `--train-ratio` (default 0.7) of the window is train, the rest is validation.
2. **Tune**: a tuner tries parameter sets on train and keeps the best score.
   - Tuners: `grid` (default) or `random`.
   - Objectives: `sharpe` (default), `cagr`, `final_return`.
3. **Fit**: ML strategies train on the train window only.
4. **Survival suite**: each test returns pass or fail with metrics.
5. **Verdict**: `pass` only if every test passed.

## Survival tests

| Test | Flag | Passes when |
|------|------|-------------|
| Out-of-sample (OOS) | `--tests oos` (default) | Validation Sharpe >= 0.5 and max drawdown no worse than -30%. |
| Period stability | `--tests period_stability` | Sharpe in 3 sub-windows is steady and never negative. |
| Perturbation | `--tests perturbation` | Equity curves stay correlated (>= 0.8) when prices get small random noise. |
| Drift | `--tests drift` | Feature distributions on train and validation stay similar (PSI <= 0.25). |
| Runs test | `--tests runs_test` | Wins and losses are not suspiciously clustered or alternating (abs z <= 3). |
| Permutation (MCPT) | `--mcpt` | Real data beats shuffled-bar data: p-value <= 0.05 over 50 shuffles. |
| MCPT with re-tuning | `--mcpt-retune` | Same, but re-tunes on every shuffle (slower, stricter). |
| Walk-forward | `--walk-forward` | Re-tuned on rolling windows, enough folds score above 0 out of sample. |

Jargon in one line:
- **Sharpe**: return per unit of volatility, annualized.
- **PSI**: population stability index, a measure of how much a distribution moved.
- **MCPT**: Monte Carlo permutation test; shuffle bars to see if the edge is just luck.
- **Walk-forward**: tune on the past, test on the next slice, roll forward, repeat.

## Examples

```bash
# Minimal: tune momentum, run OOS
uv run stonks lab run momentum --tickers AAPL.US,MSFT.US --start 2025-01-01 --end 2026-09-01

# Strict: several tests, permutation and walk-forward
uv run stonks lab run donchian_breakout --params '{"ticker": "SPY.US"}' --tickers SPY.US \
  --start 2024-01-01 --end 2026-09-01 \
  --tests oos,period_stability,perturbation,runs_test \
  --mcpt --walk-forward --wf-splits 4

# Pin some params, tune the rest, register if it passes, save JSON
uv run stonks lab run momentum --params '{"lookback_days": 60}' \
  --tickers AAPL.US --start 2025-01-01 --end 2026-09-01 \
  --register --json-out data/momentum.json
```

Other flags: `--interval 1h`, `--tuner random --budget 50`, `--grid-size 5`, `--seed`, `--wf-test-days`, `--wf-anchored/--wf-rolling`, `--mcpt-permutations`, `--mcpt-max-p`.

## Notes

- `--tickers` defaults to `[production].universe`.
- Costs come from `[backtest.costs]`; walk-forward defaults from `[lab.walk_forward]`.
- `--register` saves a passing strategy as `shadow`. It never becomes `active` on its own.
- Strategies are named by catalog id, class name, or `module:Class`. See [Strategies](Strategies).
