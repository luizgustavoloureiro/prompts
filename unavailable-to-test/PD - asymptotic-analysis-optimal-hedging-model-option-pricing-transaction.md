# PD - asymptotic-analysis-optimal-hedging-model-option-pricing-transaction (1997)

Paper: https://doi.org/10.1111/1467-9965.00034

Paper claim (abstract/summary, unproven until replicated): Davis, Panas, and Zariphopoulou (1993) and Hodges and Neuberger (1989) have presented a very appealing model for pricing European options in the presence of rehedging transaction costs. In their papers the ‘maximization of utility’ leads to a hedging strategy and an option value. The latter is different from the Black–Scholes fair value and is given by the solution of a three–dimensional free boundary problem. This problem is computationally very time–consuming. In this paper we analyze this problem in the realistic case of small transaction costs, applying simple ideas of asymptotic analysis. The problem is then reduced to an inhomogeneous diffusion equation in only two independent variables, the asset price and time. The advantages of this approach are to increase the speed at which the optimal hedging strategy is calculated and to add insight generally. Indeed, we find a very simple a

Prompt: Build and evaluate 'An Asymptotic Analysis of an Optimal Hedging Model for Option Pricing with Transaction Costs' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
