# Strategies

A strategy is a Python class that answers two questions each bar.

```mermaid
sequenceDiagram
  participant E as Engine or tick
  participant S as Strategy
  E->>S: estimate_return(ticker, as_of, lake)
  S-->>E: expected return, or None
  Note over E: keep tickers above threshold, rank them
  E->>S: decide(my_picks, portfolio, prices, as_of)
  S-->>E: list of orders
```

- `estimate_return`: how good does this ticker look now? `None` means "no view".
- `decide`: given my ranked picks and the portfolio, which orders to place?
- `parameter_spec()` lists the knobs, their bounds, and which are tunable. Tuners read only this.
- `fit()` is optional (ML strategies train on the train window).
- `applicable_asset_classes` limits which tickers a strategy sees (default `equity`).

Strategies read the lake only up to `as_of`, so they never see the future.

## Catalog

These ids work with `stonks lab run <id>`, the API and MCP.

**Classic**

| id | Idea |
|----|------|
| `buy_and_hold` | Buy one ticker once and hold it. |
| `momentum` | Buy the ticker with the best trailing return; sell holdings that drop out. |
| `donchian_breakout` | Long above the recent high channel, flat below the low. |
| `trendline_breakout` | Long when price breaks a fitted resistance line. |
| `rsi_pca` | PCA over many RSI periods with a linear model (ML, uses `fit`). |

**Fundamentals and macro**

| id | Idea |
|----|------|
| `quality_value` | Score value and quality from statements, only after their `filing_date`. |
| `macro_regime_filter` | Wraps any strategy; trades only when a macro series says risk-on. |

**neurotrader888 indicators**

| id | Idea |
|----|------|
| `ma_crossover` | Long while the fast moving average is above the slow one. |
| `volatility_hawkes` | Long on a volatility breakout measured by a Hawkes process. |
| `visibility_graph_path` | Long when the price visibility graph looks bullish. |
| `vsa` | Volume spread analysis: range vs volume deviation. |
| `market_profile_sr` | Trade breaks of support and resistance found by market profile. |
| `intramarket_difference` | Trade one market on its trend relative to another. |

**Patterns**

| id | Idea |
|----|------|
| `head_shoulders` | Long the inverse head and shoulders breakout. |
| `flag_pennant` | Long the breakout of a bull flag or pennant. |
| `harmonic_xabcd` | Long bullish harmonic patterns (Gartley, Bat, Crab, ...). |
| `market_structure_break` | Long a break of hierarchical market structure. |

**Filters and ML**

| id | Idea |
|----|------|
| `feature_regime_filter` | Wraps any strategy; goes flat when entropy, reversibility or runs say "unsafe". |
| `last_trade_filter` | Wraps any strategy; takes an entry only after its last trade lost (or won). |
| `pip_miner` | Mines price patterns with k-means and trades the best cluster. |
| `trendline_meta_label` | Trendline breakouts filtered by a random forest. |

**Rule-based**

| id | Idea |
|----|------|
| `rule_based` | Defined by a JSON spec, no code. Built in the [Strategy Studio](Strategy-Studio). Available through the API catalog, not `stonks lab run`. |

Details: `docs/strategies/nt888-*.md` in the repo.

## Long-only

The broker cannot short. Sells are clipped to what you hold. Wherever an original strategy would go short, the Stonks version goes flat.

## Add your own strategy

1. Write a failing test under `tests/unit/`.
2. Add a module in `src/stonks/strategies/examples/` (file name must not start with `_`).

```python
from stonks.core.params import ParameterSpec
from stonks.strategies.base import BaseStrategy

class MyIdea(BaseStrategy):
    id = "my_idea"

    @classmethod
    def parameter_spec(cls):
        return [ParameterSpec(name="lookback", kind="int", default=20, bounds=(5, 100))]

    def estimate_return(self, ticker, as_of, lake):
        ...  # read bars with timestamp <= as_of, return a float or None

    def decide(self, my_picks, portfolio, prices, as_of):
        ...  # return a list of Order
```

3. It appears in the catalog automatically. Run `uv run stonks lab run my_idea --tickers ... --start ... --end ...`.
