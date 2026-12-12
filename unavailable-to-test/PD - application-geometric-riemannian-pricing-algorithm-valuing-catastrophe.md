# PD - application-geometric-riemannian-pricing-algorithm-valuing-catastrophe (2026)

Paper: https://arxiv.org/abs/2610.37171

## Prompt

Build this strategy and **show the result of applying it** — a backtest report with numbers, not just code.
Strategy core from the paper: Build 'An Application of Geometric Riemannian Pricing Algorithm for Valuing Catastrophe Bonds in Incomplete Markets: Market-Consistent Financial Entropy and the Split of Frequency and Severity Risk Premia' only if the paid/licensed data it needs is actually available: name the exact dataset, vendor fields and point-in-time timestamps, include costs/liquidity/borrow, walk-forward out of sample, and kill it if the effect is illiquid-only or vanishes after costs. until licensed data exists. This needs paid/licensed/proprietary data as named above; if that data is unavailable, stop and say so - Point-in-time only, include costs and liquidity, test out of sample.
First extract the paper's exact rules, parameters, universe and claimed results (cite section/table for each); where the paper is silent, use the defaults below and flag them as assumptions. Category: rates / credit. Research only — no automatic trades, not investment advice.

**Data (unavailable-to-test):** needs the paid/licensed/proprietary data named in the paper/original prompt. If that data is unavailable, stop and say so — never fabricate it or substitute a free proxy without labelling the result a different strategy.

### 1. Strategy rules (state precisely before coding)
- **Universe:** the instruments in the paper (cash bonds, futures, ETFs, CDS indices); fix tenor buckets and on/off-the-run rules.
- **Signal:** the paper's signal (curve, spread, term premium, carry/roll-down) from closes/yields available at t.
- **Entry:** enter long/short duration or spread position per signal; hedge ratio (DV01/spread DV01) stated.
- **Exit:** exit on signal reversal, tenor roll, or stop; futures roll dates and financing stated
- **Rebalance / timing:** per the paper (weekly/monthly typical); roll schedule fixed in advance.
- **Position sizing:** DV01-neutral or vol-targeted sizing with leverage/financing cap stated.
- **Parameters** (paper values override defaults; test the full range):

| Parameter | Default | Range to test |
|---|---|---|
| lookback | paper default | 1-12 months |
| tenor bucket | paper default | 2y/5y/10y/30y |
| hedge ratio | DV01-neutral | beta 0.5-1.5 |
| vol target | paper default | 2%-10% |
| rebalance | paper default | weekly/monthly |

### 2. Backtest protocol
- Deterministic, unit-tested implementation; fixed random seed if any stochastic step; no look-ahead (signal at t uses only data knowable at t, trades at first tradeable price after).
- Costs in the base case, not as an afterthought: bid-ask, futures roll, repo/financing, CDS premium accrual, slippage on tenor switches. Report gross and net side by side.
- Split sample in-sample vs out-of-sample (walk-forward where the paper/strategy allows); parameters chosen on in-sample only, frozen for out-of-sample. State exact split dates.
- Benchmark: duration-matched Treasury buy-and-hold (or cash) and naive carry/roll-down baseline, over identical dates and cost assumptions.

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
- **Regime breakdown:** rising vs falling yields, curve steepening vs flattening, credit stress vs calm, QE/QT periods if in sample; report return/Sharpe/drawdown per regime.
- **Cost stress:** double spreads/fees/slippage; report where the edge breaks.
- **Sub-period stability:** rolling 1-year Sharpe/return; flag dependence on a single year or handful of trades.

### 5. Compare with the paper
- Quote the paper's claimed headline result (metric, period, gross/net, universe) and put your replicated number next to it.
- Explain any gap: data differences, costs, universe/survivorship, parameter choices, sample period, or likely overfitting in the original. Extraordinary claims stay unproven until replicated net of costs out of sample.

### 6. Kill criteria (decide before seeing results)
Kill / do not trade this strategy if any hold out of sample, net of costs:
- Sharpe ≤ benchmark Sharpe, or max drawdown materially worse than benchmark with no compensating return.
- Edge exists only at one parameter point, one regime, or before costs.
- Net return below duration-matched benchmark out of sample or losses concentrate in one regime with no offset.
State the verdict plainly: **replicated / partially replicated / failed**, with the numbers that forced it.
