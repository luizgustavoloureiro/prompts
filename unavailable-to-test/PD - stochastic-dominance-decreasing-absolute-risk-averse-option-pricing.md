# PD - stochastic-dominance-decreasing-absolute-risk-averse-option-pricing (1989)

Paper: https://doi.org/10.1287/mnsc.35.1.51

Paper claim (abstract/summary, unproven until replicated): Merton, Perrakis and Ryan, Levy, and Ritchken have established option pricing bounds under first and second stochastic dominance preferences. These bounds are particularly important for valuing contingent claims when continuous trading in the claim and/or underlying security does not exist. This article provides option bounds under higher orders of dominance. Specifically, option bounds are obtained by solving mathematical programs where preference structures on prices are represented by constraints. For first, second, third and higher orders of stochastic dominance preferences, the special linear structure of the mathematical programs allow analytical solutions to be obtained for the bounds. For DARA preferences, third order stochastic dominance, while being necessary, is not sufficient and additional constraints must be imposed. Unfortunately these additional constraints are nonlinear.

Prompt: Build and evaluate 'On Stochastic Dominance and Decreasing Absolute Risk Averse Option Pricing Bounds' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
