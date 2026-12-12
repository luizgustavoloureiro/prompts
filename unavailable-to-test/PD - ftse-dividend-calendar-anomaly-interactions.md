# PD - ftse-dividend-calendar-anomaly-interactions (2025)

Paper: https://ideas.repec.org/a/kap/rqfnac/v64y2025i2d10.1007_s11156-024-01321-0.html

## Prompt

Build this strategy and **show the result of applying it** — a backtest report with numbers, not just code.
Strategy core from the paper: Unavailable to test faithfully without paid/licensed data: the core signal (ftse dividend calendar PD) needs proprietary event/deal/analyst/ownership/intraday or constituent-history data not in free sources; do not proxy it and claim replication. If licensed data is obtained, rebuild point-in-time events, pre-register window/benchmark, use next-open execution, 10/25/50bp costs plus borrow, cluster by event date, and judge on walk-forward/OOS and post-publication data only. Skeptical: announcement returns are not capturable alpha; check leakage, selection into the event, confounding concurrent news and multiple testing.
First extract the paper's exact rules, parameters, universe and claimed results (cite section/table for each); where the paper is silent, use the defaults below and flag them as assumptions. Category: equity factor / cross-section. Research only — no automatic trades, not investment advice.

**Data (unavailable-to-test):** needs the paid/licensed/proprietary data named in the paper/original prompt. If that data is unavailable, stop and say so — never fabricate it or substitute a free proxy without labelling the result a different strategy.

### 1. Strategy rules (state precisely before coding)
- **Universe:** the equity universe in the paper (exchange, market-cap/liquidity filters, survivorship-free); point-in-time fundamentals only.
- **Signal:** the paper's characteristic/signal computed from data publicly available at formation (filing lags respected); winsorisation/standardisation as specified.
- **Entry:** form long (and short if the paper does) portfolios by quantile/rank at formation; state weighting (equal/value) and buffer rules.
- **Exit:** hold until next formation date; delisting returns included; corporate actions handled point-in-time
- **Rebalance / timing:** per the paper (monthly/quarterly/annual formation).
- **Position sizing:** quantile portfolios with per-name cap; long-short gross/net exposure and beta reported.
- **Parameters** (paper values override defaults; test the full range):

| Parameter | Default | Range to test |
|---|---|---|
| formation frequency | paper default | monthly/quarterly/annual |
| quantile | paper default | decile/quintile |
| weighting | paper default | equal/value |
| liquidity filter | paper default | price/mktcap variants |
| holding period | paper default | 1-12 months |

### 2. Backtest protocol
- Deterministic, unit-tested implementation; fixed random seed if any stochastic step; no look-ahead (signal at t uses only data knowable at t, trades at first tradeable price after).
- Costs in the base case, not as an afterthought: spread/fees/slippage by size bucket, borrow for shorts, turnover at each formation, market impact for small caps. Report gross and net side by side.
- Split sample in-sample vs out-of-sample (walk-forward where the paper/strategy allows); parameters chosen on in-sample only, frozen for out-of-sample. State exact split dates.
- Benchmark: value-weighted universe index and the relevant Fama-French-style factor baseline, over identical dates and cost assumptions.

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
- **Regime breakdown:** bull vs bear, growth vs value regimes, high vs low rates, pre/post publication of the anomaly (decay check); report return/Sharpe/drawdown per regime.
- **Cost stress:** double spreads/fees/slippage; report where the edge breaks.
- **Sub-period stability:** rolling 1-year Sharpe/return; flag dependence on a single year or handful of trades.

### 5. Compare with the paper
- Quote the paper's claimed headline result (metric, period, gross/net, universe) and put your replicated number next to it.
- Explain any gap: data differences, costs, universe/survivorship, parameter choices, sample period, or likely overfitting in the original. Extraordinary claims stay unproven until replicated net of costs out of sample.

### 6. Kill criteria (decide before seeing results)
Kill / do not trade this strategy if any hold out of sample, net of costs:
- Sharpe ≤ benchmark Sharpe, or max drawdown materially worse than benchmark with no compensating return.
- Edge exists only at one parameter point, one regime, or before costs.
- Alpha insignificant after costs/factor adjustment out of sample, or concentrated in untradeable microcaps.
State the verdict plainly: **replicated / partially replicated / failed**, with the numbers that forced it.
