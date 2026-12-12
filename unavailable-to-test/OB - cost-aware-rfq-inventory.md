# OB - cost-aware-rfq-inventory (2026)

Paper: https://arxiv.org/abs/2612.10372

## Prompt

Build this strategy and **show the result of applying it** — a backtest report with numbers, not just code.
Strategy core from the paper: As reported in the abstract: a self-financing inventory-control framework treating inventory as a controlled walker, with partial exchange resets, tested in a synthetic offline RFQ engine. The conventional controller earned more mean PnL; the reset controller paid lower fees, carried lower squared inventory, and had a less negative 5th PnL percentile. Headline PnL numbers in the retrieved abstract were placeholders — do not quote them.
First extract the paper's exact rules, parameters, universe and claimed results (cite section/table for each); where the paper is silent, use the defaults below and flag them as assumptions. Category: general strategy. Research only — no automatic trades, not investment advice.

**Data (unavailable-to-test):** needs licensed order-book depth (Reuters/LSEG via the Real-Time SDK, https://github.com/Refinitiv/Real-Time-SDK; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so — never fabricate book data or call simulated depth Reuters data.

### 1. Strategy rules (state precisely before coding)
- **Universe:** the universe/instruments named in the paper, with liquidity and survivorship rules stated.
- **Signal:** the paper's exact signal, computed only from data available at decision time t.
- **Entry:** enter when the paper's entry condition triggers, at the first tradeable price after the signal is knowable.
- **Exit:** exit on the paper's exit/stop/horizon rule, whichever comes first; state precedence
- **Rebalance / timing:** per the paper; signal date and trade date separated to prevent look-ahead.
- **Position sizing:** volatility-scaled sizing with per-position and gross-exposure caps stated.
- **Parameters** (paper values override defaults; test the full range):

| Parameter | Default | Range to test |
|---|---|---|
| lookback/window | paper default | 0.5x-2x |
| entry threshold | paper default | 0.5x-2x |
| holding period | paper default | 0.5x-2x |
| vol target | 10% | 5%-20% |
| rebalance | paper default | daily/weekly/monthly |

### 2. Backtest protocol
- Deterministic, unit-tested implementation; fixed random seed if any stochastic step; no look-ahead (signal at t uses only data knowable at t, trades at first tradeable price after).
- Costs in the base case, not as an afterthought: spread, fees, slippage, borrow/financing where applicable, turnover-driven costs. Report gross and net side by side.
- Split sample in-sample vs out-of-sample (walk-forward where the paper/strategy allows); parameters chosen on in-sample only, frozen for out-of-sample. State exact split dates.
- Benchmark: buy-and-hold of the same universe and the simplest naive version of the strategy (no filter/overlay), over identical dates and cost assumptions.

### 3. Results table (required output — fill every row)
| Metric | In-sample | Out-of-sample | Full period | Benchmark (full) |
|---|---|---|---|---|
| Total return (net) | | | | |
| Annualised return (net) | | | | |
| Annualised volatility | | | | |
| Sharpe ratio (net) | | | | |
| Sortino ratio | | | | |
| Max drawdown (peak-to-trough, with dates) | | | | |
| Win rate (% positive trades/periods) | | | | |
| Number of trades / positions | | | | |
| Turnover (annualised) | | | | |
| Average exposure (gross/net) | | | | |
| Gross return before costs | | | | |
| Total costs paid (% NAV) | | | | |
| Best / worst month | | | | |

Plus: equity curve (net, vs benchmark), drawdown curve, monthly/annual return table, and trade/position log summary.

### 4. Robustness checks
- **Parameter sensitivity:** re-run across the ranges in §1; report whether the result is a plateau or a single lucky point.
- **Regime breakdown:** bull vs bear, high vs low volatility, rising vs falling rates (or the paper's own regime split); report return/Sharpe/drawdown per regime.
- **Cost stress:** double spreads/fees/slippage; report where the edge breaks.
- **Sub-period stability:** rolling 1-year Sharpe/return; flag dependence on a single year or handful of trades.

### 5. Compare with the paper
- Quote the paper's claimed headline result (metric, period, gross/net, universe) and put your replicated number next to it.
- Explain any gap: data differences, costs, universe/survivorship, parameter choices, sample period, or likely overfitting in the original. Extraordinary claims stay unproven until replicated net of costs out of sample.

### 6. Kill criteria (decide before seeing results)
Kill / do not trade this strategy if any hold out of sample, net of costs:
- Sharpe ≤ benchmark Sharpe, or max drawdown materially worse than benchmark with no compensating return.
- Edge exists only at one parameter point, one regime, or before costs.
- Net out-of-sample result does not beat the naive baseline, or depends on one parameter/regime.
State the verdict plainly: **replicated / partially replicated / failed**, with the numbers that forced it.
