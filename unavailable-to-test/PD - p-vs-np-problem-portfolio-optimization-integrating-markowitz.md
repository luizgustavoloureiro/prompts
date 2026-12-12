# PD - p-vs-np-problem-portfolio-optimization-integrating-markowitz (2026)

Paper: https://arxiv.org/abs/2603.15652

## Prompt

Build this strategy and **show the result of applying it** — a backtest report with numbers, not just code.
Strategy core from the paper: Build 'P vs NP Problem in Portfolio Optimization: Integrating the Markowitz-CAPM Framework with Cardinality Constraints and Black-Scholes Derivative Pricing' only if the paid/licensed data it needs is actually available: name the exact dataset, vendor fields and point-in-time timestamps, include costs/liquidity/borrow, walk-forward out of sample, and kill it if the effect is illiquid-only or vanishes after costs. until licensed data exists. This needs paid/licensed/proprietary data as named above; if that data is unavailable, stop and say so - Point-in-time only, include costs and liquidity, test out of sample.
First extract the paper's exact rules, parameters, universe and claimed results (cite section/table for each); where the paper is silent, use the defaults below and flag them as assumptions. Category: portfolio / allocation / risk. Research only — no automatic trades, not investment advice.

**Data (unavailable-to-test):** needs the paid/licensed/proprietary data named in the paper/original prompt. If that data is unavailable, stop and say so — never fabricate it or substitute a free proxy without labelling the result a different strategy.

### 1. Strategy rules (state precisely before coding)
- **Universe:** the asset classes/instruments in the paper with exact tickers/proxies; cash and leverage rules stated.
- **Signal:** expected-return/risk inputs estimated only from data up to each rebalance date (expanding or rolling window per the paper); shrinkage/constraints exactly as specified.
- **Entry:** trade to target weights at each rebalance; no-trade band if the paper uses one; corporate actions/dividends reinvested consistently.
- **Exit:** weights held until next scheduled rebalance or risk-limit breach (vol/drawdown cap) per the paper
- **Rebalance / timing:** per the paper (monthly/quarterly typical); estimation window and rebalance dates fixed in advance.
- **Position sizing:** the paper's weighting scheme with stated caps (per-asset, leverage, turnover); report both constrained and unconstrained if the paper does.
- **Parameters** (paper values override defaults; test the full range):

| Parameter | Default | Range to test |
|---|---|---|
| estimation window | paper default | 1-10 years |
| rebalance frequency | paper default | monthly/quarterly/annual |
| per-asset cap | paper default | 10%-60% |
| vol/risk target | paper default | 5%-20% |
| turnover/no-trade band | paper default | 0%-5% |

### 2. Backtest protocol
- Deterministic, unit-tested implementation; fixed random seed if any stochastic step; no look-ahead (signal at t uses only data knowable at t, trades at first tradeable price after).
- Costs in the base case, not as an afterthought: fees/spread/slippage on weight changes, financing on leverage, taxes excluded unless the paper includes them (state it). Report gross and net side by side.
- Split sample in-sample vs out-of-sample (walk-forward where the paper/strategy allows); parameters chosen on in-sample only, frozen for out-of-sample. State exact split dates.
- Benchmark: 60/40 (or equal-weight universe) and the paper's own naive benchmark, rebalanced identically, over identical dates and cost assumptions.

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
- **Regime breakdown:** rising vs falling rates, equity bull vs bear, high vs low cross-asset correlation, inflation regimes; report return/Sharpe/drawdown per regime.
- **Cost stress:** double spreads/fees/slippage; report where the edge breaks.
- **Sub-period stability:** rolling 1-year Sharpe/return; flag dependence on a single year or handful of trades.

### 5. Compare with the paper
- Quote the paper's claimed headline result (metric, period, gross/net, universe) and put your replicated number next to it.
- Explain any gap: data differences, costs, universe/survivorship, parameter choices, sample period, or likely overfitting in the original. Extraordinary claims stay unproven until replicated net of costs out of sample.

### 6. Kill criteria (decide before seeing results)
Kill / do not trade this strategy if any hold out of sample, net of costs:
- Sharpe ≤ benchmark Sharpe, or max drawdown materially worse than benchmark with no compensating return.
- Edge exists only at one parameter point, one regime, or before costs.
- No improvement in net Sharpe/drawdown vs the naive benchmark out of sample, or turnover costs erase the gross gain.
State the verdict plainly: **replicated / partially replicated / failed**, with the numbers that forced it.
