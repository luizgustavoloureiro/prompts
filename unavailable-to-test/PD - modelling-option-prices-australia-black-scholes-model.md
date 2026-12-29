# PD - modelling-option-prices-australia-black-scholes-model (1983)

Paper: https://doi.org/10.1177/031289628300800101

Paper claim (abstract/summary, unproven until replicated): This paper provides evidence on the ability of the Black-Scholes model to price options traded on the Australian market. The only variable in the Black-Scholes model which is likely to be subject to significant measurement error is the standard deviation rate. Two different methods of estimation are examined here: historically-based and implied standard deviations. Using historical estimates of the standard deviation rates resulted in significant underpricing by the model relative to the market. This underpricing was consistent across in/out and short/long options with the latter proving particularly troublesome for the model. As would be expected, the use of weighted implied standard deviation (lagged one month), greatly improves the pricing ability of the model. Mean pricing differences were small in absolute terms and very few remained statistically significant.

Prompt: Build and evaluate 'Modelling Option Prices in Australia Using the Black-Scholes Model' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
