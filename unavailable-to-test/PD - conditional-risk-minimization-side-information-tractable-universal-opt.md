# PD - conditional-risk-minimization-side-information-tractable-universal-opt (2025)

Paper: https://arxiv.org/abs/2509.23128

## Prompt

Build this strategy and **show the result of applying it** — a backtest report with numbers, not just code.
Strategy core from the paper: Build 'Conditional Risk Minimization with Side Information: A Tractable, Universal Optimal Transport Framework' only if the paid/licensed data it needs is actually available: name the exact dataset, vendor fields and point-in-time timestamps, include costs/liquidity/borrow, walk-forward out of sample, and kill it if the effect is illiquid-only or vanishes after costs. until licensed data exists. This needs paid/licensed/proprietary data as named above; if that data is unavailable, stop and say so - Point-in-time only, include costs and liquidity, test out of sample.
First extract the paper's exact rules, parameters, universe and claimed results (cite section/table for each); where the paper is silent, use the defaults below and flag them as assumptions. Category: momentum / trend. Research only — no automatic trades, not investment advice.

**Data (unavailable-to-test):** needs the paid/licensed/proprietary data named in the paper/original prompt. If that data is unavailable, stop and say so — never fabricate it or substitute a free proxy without labelling the result a different strategy.

### 1. Strategy rules (state precisely before coding)
- **Universe:** the asset universe in the paper (equities/futures/ETFs/crypto as stated); survivorship-free membership.
- **Signal:** the paper's momentum/trend signal (lookback return, MA cross, breakout) computed on closes up to t-1, traded at t.
- **Entry:** enter long (and short only if the paper allows) when the signal ranks/triggers per the paper; skip names failing liquidity/vol filters.
- **Exit:** exit on signal reversal/rank drop, trailing stop, or scheduled rebalance, per the paper; state which dominates
- **Rebalance / timing:** per the paper (weekly/monthly typical); signal and trade dates separated by one session to avoid look-ahead.
- **Position sizing:** volatility-targeted position sizing (base 10% annual vol per position, portfolio cap stated); equal-weight variant reported too.
- **Parameters** (paper values override defaults; test the full range):

| Parameter | Default | Range to test |
|---|---|---|
| lookback | paper default | 1-12 months |
| holding/rebalance | paper default | 1 week-6 months |
| skip period | paper default (else 1 month equities) | 0-2 months |
| vol target | 10% | 5%-20% |
| top/bottom quantile | paper default | decile/quintile/tercile |

### 2. Backtest protocol
- Deterministic, unit-tested implementation; fixed random seed if any stochastic step; no look-ahead (signal at t uses only data knowable at t, trades at first tradeable price after).
- Costs in the base case, not as an afterthought: spread/fees/slippage per rebalance, turnover-driven costs, borrow for shorts, futures roll if applicable. Report gross and net side by side.
- Split sample in-sample vs out-of-sample (walk-forward where the paper/strategy allows); parameters chosen on in-sample only, frozen for out-of-sample. State exact split dates.
- Benchmark: equal-weight universe buy-and-hold and plain 12-1 momentum (or 200-day trend) baseline, over identical dates and cost assumptions.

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
- **Regime breakdown:** bull vs bear vs sideways, momentum-crash periods, high vs low vol, rising vs falling rates; report return/Sharpe/drawdown per regime.
- **Cost stress:** double spreads/fees/slippage; report where the edge breaks.
- **Sub-period stability:** rolling 1-year Sharpe/return; flag dependence on a single year or handful of trades.

### 5. Compare with the paper
- Quote the paper's claimed headline result (metric, period, gross/net, universe) and put your replicated number next to it.
- Explain any gap: data differences, costs, universe/survivorship, parameter choices, sample period, or likely overfitting in the original. Extraordinary claims stay unproven until replicated net of costs out of sample.

### 6. Kill criteria (decide before seeing results)
Kill / do not trade this strategy if any hold out of sample, net of costs:
- Sharpe ≤ benchmark Sharpe, or max drawdown materially worse than benchmark with no compensating return.
- Edge exists only at one parameter point, one regime, or before costs.
- Net Sharpe below the plain momentum/trend baseline out of sample, or crash drawdown worse than benchmark with no compensating return.
State the verdict plainly: **replicated / partially replicated / failed**, with the numbers that forced it.
