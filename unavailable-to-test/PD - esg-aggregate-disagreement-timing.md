# PD - esg-aggregate-disagreement-timing (2024)

Paper: https://research.birmingham.ac.uk/en/publications/esg-and-aggregate-disagreement

## Prompt

Build this strategy and **show the result of applying it** — a backtest report with numbers, not just code.
Strategy core from the paper: Test this signal: long low-ESG/short high-ESG only when aggregate disagreement is high, using licensed ESG scores (US/EU/UK). Name the exact paid/licensed/proprietary dataset and vendor first; if unavailable, stop and say so - Point-in-time only: use publication/filing timestamps as first tradable, lag vendor revisions, exclude restated/backfilled history. Pre-register universe, formation, holding period and gross-vs-net reporting before testing.
First extract the paper's exact rules, parameters, universe and claimed results (cite section/table for each); where the paper is silent, use the defaults below and flag them as assumptions. Category: equity factor / cross-section (ESG timing). Research only — no automatic trades, not investment advice.

**Data (unavailable-to-test):** needs the paid/licensed/proprietary data named in the paper/original prompt. If that data is unavailable, stop and say so — never fabricate it or substitute a free proxy without labelling the result a different strategy.

### 1. Strategy rules (state precisely before coding)
- **Universe:** the paper's US/EU/UK equity universe with licensed ESG scores; survivorship-free, point-in-time constituents, market-cap/liquidity filters stated.
- **Signal:** firm ESG score (low vs high) interacted with aggregate ESG disagreement across raters; trade only in the paper's high-disagreement state, using scores as first published (lag vendor revisions, no backfilled/restated history).
- **Entry:** at formation, long the low-ESG quantile and short the high-ESG quantile only when aggregate disagreement is high; otherwise flat/cash (state which). First tradeable price after score publication.
- **Exit:** hold until next formation date or until disagreement falls below the paper's threshold, whichever the paper specifies; delisting returns included.
- **Rebalance / timing:** per the paper (monthly/quarterly formation typical); disagreement state measured only from data available at formation.
- **Position sizing:** quantile portfolios, equal- or value-weighted as in the paper, per-name cap; long-short gross/net exposure and beta reported.
- **Parameters** (paper values override defaults; test the full range):

| Parameter | Default | Range to test |
|---|---|---|
| disagreement threshold | paper default | median / tercile / quartile cutoffs |
| ESG quantile | paper default | decile/quintile/tercile |
| weighting | paper default | equal/value |
| formation frequency | paper default | monthly/quarterly/annual |
| holding period | paper default | 1-12 months |
| score lag | paper default | 0-6 months |

### 2. Backtest protocol
- Deterministic, unit-tested implementation; fixed random seed if any stochastic step; no look-ahead (signal at t uses only data knowable at t, trades at first tradeable price after).
- Costs in the base case, not as an afterthought: spread/fees/slippage by size bucket, borrow for shorts, turnover at each formation and on disagreement-state switches, market impact for small caps. Report gross and net side by side.
- Split sample in-sample vs out-of-sample (walk-forward where the paper/strategy allows); parameters chosen on in-sample only, frozen for out-of-sample. State exact split dates.
- Benchmark: value-weighted universe index, the unconditional low-minus-high ESG portfolio (no disagreement timing), and a Fama-French-style factor baseline, over identical dates and cost assumptions — the timing overlay must beat the unconditional version.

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
- **Regime breakdown:** high vs low aggregate disagreement, US vs EU vs UK, bull vs bear / calm vs volatile markets; report return/Sharpe/drawdown per regime.
- **Cost stress:** double spreads/fees/slippage; report where the edge breaks.
- **Sub-period stability:** rolling 1-year Sharpe/return; flag dependence on a single year or handful of trades.

### 5. Compare with the paper
- Quote the paper's claimed headline result (metric, period, gross/net, universe) and put your replicated number next to it.
- Explain any gap: data differences, costs, universe/survivorship, parameter choices, sample period, or likely overfitting in the original. Extraordinary claims stay unproven until replicated net of costs out of sample.

### 6. Kill criteria (decide before seeing results)
Kill / do not trade this strategy if any hold out of sample, net of costs:
- Sharpe ≤ benchmark Sharpe, or max drawdown materially worse than benchmark with no compensating return.
- Edge exists only at one parameter point, one regime, or before costs.
- Timed version does not beat the unconditional low-minus-high ESG portfolio net of costs out of sample, alpha is insignificant after factor adjustment, or the result depends on backfilled/restated ESG scores or one region/period.
State the verdict plainly: **replicated / partially replicated / failed**, with the numbers that forced it.
