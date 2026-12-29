# PD - pricing-european-put-option-geometric-brownian-motion-stochastic (2017)

Paper: https://doi.org/10.11648/j.acm.20170605.11

Paper claim (abstract/summary, unproven until replicated): Stochastic volatility models were introduced because option prices have been mis-priced using Black-Scholes model. In this work, focus is made on pricing European put option in a Geometric Brownian Motion (GBM) stochastic volatility model with uncorrelated stock and volatility. The option is priced using two numerical methods (Crank-Nicolson and Alternating Direction Implicit (ADI) finite difference). Numerical schemes were considered because the closed form solution to the model could not be obtained. The change in option value due to changes in volatility, maturity time and market price of volatility risk are considered and comparison between the efficiency of the numerical methods by computing the CPU time was made.

Prompt: Build and evaluate 'Pricing European Put Option in a Geometric Brownian Motion Stochastic Volatility Model' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
