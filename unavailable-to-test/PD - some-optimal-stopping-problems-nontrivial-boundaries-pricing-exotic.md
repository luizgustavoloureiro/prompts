# PD - some-optimal-stopping-problems-nontrivial-boundaries-pricing-exotic (2001)

Paper: https://doi.org/10.1239/jap/1005091029

Paper claim (abstract/summary, unproven until replicated): We solve the following three optimal stopping problems for different kinds of options, based on the Black-Scholes model of stock fluctuations. (i) The perpetual lookback American option for the running maximum of the stock price during the life of the option. This problem is more difficult than the closely related one for the Russian option, and we show that for a class of utility functions the free boundary is governed by a nonlinear ordinary differential equation. (ii) A new type of stock option, for a company, where the company provides a guaranteed minimum as an added incentive in case the market appreciation of the stock is low, thereby making the option more attractive to the employee. We show that the value of this option is given by solving a nonalgebraic equation. (iii) A new call option for the option buyer who is risk-averse and gets to choose, a priori , a fixed constant l as

Prompt: Build and evaluate 'Some optimal stopping problems with nontrivial boundaries for pricing exotic options' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

## Exact rules to implement
State the exact signal, entry/exit, universe, rebalance schedule, position sizing and every parameter with its default and the range you will test; flag any rule the paper leaves ambiguous and the choice you made. Costs: fees+spread+slippage at {0,5,10,25} bps per trade (intraday/options/perps: state bps, funding, borrow and latency separately); financing on any leverage at T-bill+spread. Gross and net both reported.

## Deterministic backtest
Deterministic, unit-tested implementation (fixed seed, next-bar fills, adjusted prices, no look-ahead in features, universe or corporate actions; signal uses only data <= t). Unit tests for signal, sizing, rebalance and endpoint/special cases. State sample, survivorship handling, and every ambiguity vs the paper.

## Results table (required)
Strategy vs benchmark (SPY / equal-weight / classic baseline as appropriate): total return, CAGR, volatility, Sharpe, Sortino, max drawdown, Calmar, win rate, turnover, number of trades, average/max exposure, benchmark return/Sharpe, and gross vs net of fees, spread, slippage and financing/borrow.

## Validation
In-sample vs out-of-sample/walk-forward split, parameter sensitivity across the stated ranges (full grid, not just the winner), regime/subperiod breakdown, and multiple-testing awareness (how many variants were tried). Output the equity curve and drawdown series (data + chart) for strategy vs benchmark.

## Verdict and kill criteria
State kill criteria before running: what net out-of-sample result means the strategy fails. Compare your net result with the paper's claimed result and explain the gap (costs, sample, universe, look-ahead, multiple testing, exposure/beta rather than alpha).
