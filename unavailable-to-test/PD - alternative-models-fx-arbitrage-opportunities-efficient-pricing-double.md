# PD - alternative-models-fx-arbitrage-opportunities-efficient-pricing-double (2023)

Paper: https://arxiv.org/abs/2312.03915

## Prompt

Build this strategy and **show the result of applying it** — a backtest report with numbers, not just code.
Strategy core from the paper: Build 'Alternative models for FX, arbitrage opportunities and efficient pricing of double barrier options in Lévy models' only if the paid/licensed data it needs is actually available: name the exact dataset, vendor fields and point-in-time timestamps, include costs/liquidity/borrow, walk-forward out of sample, and kill it if the effect is illiquid-only or vanishes after costs. until licensed data exists. This needs paid/licensed/proprietary data as named above; if that data is unavailable, stop and say so - Point-in-time only, include costs and liquidity, test out of sample.
First extract the paper's exact rules, parameters, universe and claimed results (cite section/table for each); where the paper is silent, use the defaults below and flag them as assumptions. Category: FX / carry. Research only — no automatic trades, not investment advice.

**Data (unavailable-to-test):** needs the paid/licensed/proprietary data named in the paper/original prompt. If that data is unavailable, stop and say so — never fabricate it or substitute a free proxy without labelling the result a different strategy.

### 1. Strategy rules (state precisely before coding)
- **Universe:** the currency pairs/basket in the paper; fix base currency, spot vs forward/NDF, and fixing source/time.
- **Signal:** the paper's signal (rate differential, momentum, value/PPP, order flow) from data published before the trade timestamp.
- **Entry:** enter long/short per signal ranking/threshold at the stated fixing; roll forwards on the paper's schedule.
- **Exit:** exit on signal flip, stop, or scheduled rebalance; crash-protection overlay only if the paper specifies it
- **Rebalance / timing:** per the paper (daily/monthly typical) with fixing-time discipline.
- **Position sizing:** volatility-scaled per pair, portfolio vol target stated; leverage cap explicit.
- **Parameters** (paper values override defaults; test the full range):

| Parameter | Default | Range to test |
|---|---|---|
| lookback | paper default | 1-12 months |
| basket size (long/short) | paper default | 1-5 per side |
| vol target | 10% | 5%-15% |
| stop-loss | paper default | none/5%/10% |
| rebalance | paper default | weekly/monthly |

### 2. Backtest protocol
- Deterministic, unit-tested implementation; fixed random seed if any stochastic step; no look-ahead (signal at t uses only data knowable at t, trades at first tradeable price after).
- Costs in the base case, not as an afterthought: spot/forward bid-ask, roll costs, interest differential actually earned/paid, slippage at fixing. Report gross and net side by side.
- Split sample in-sample vs out-of-sample (walk-forward where the paper/strategy allows); parameters chosen on in-sample only, frozen for out-of-sample. State exact split dates.
- Benchmark: equal-weight carry basket and USD cash / base-currency buy-and-hold, over identical dates and cost assumptions.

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
- **Regime breakdown:** risk-on vs risk-off, USD bull vs bear, carry-crash episodes, high vs low rate dispersion; report return/Sharpe/drawdown per regime.
- **Cost stress:** double spreads/fees/slippage; report where the edge breaks.
- **Sub-period stability:** rolling 1-year Sharpe/return; flag dependence on a single year or handful of trades.

### 5. Compare with the paper
- Quote the paper's claimed headline result (metric, period, gross/net, universe) and put your replicated number next to it.
- Explain any gap: data differences, costs, universe/survivorship, parameter choices, sample period, or likely overfitting in the original. Extraordinary claims stay unproven until replicated net of costs out of sample.

### 6. Kill criteria (decide before seeing results)
Kill / do not trade this strategy if any hold out of sample, net of costs:
- Sharpe ≤ benchmark Sharpe, or max drawdown materially worse than benchmark with no compensating return.
- Edge exists only at one parameter point, one regime, or before costs.
- Carry crashes erase cumulative gains out of sample or net Sharpe < naive carry basket.
State the verdict plainly: **replicated / partially replicated / failed**, with the numbers that forced it.
