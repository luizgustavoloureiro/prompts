# PD - exotic-options-pricing-continuous-time-monte-carlo-simulations (2024)

Paper: https://doi.org/10.54254/2753-8818/34/20240765

Paper claim (abstract/summary, unproven until replicated): Exotic options are options with special properties. The holder of an exotic option may have some unusual rights, for example decide the time to start the contract or the decision to become a call or a put. The payoff of an exotic option may have unique characteristic, for example it may depend on the max or min of the underlying price in the history. Based on Black-Scholes Model, these options can be viewed from two different perspectives. One is to specify the distribution and compute the expectation. The other is using replicating portfolio. The former is related to martingale theory, while the latter involves solving a PDE. In this essay, well look at how to value various kinds of options and contrast analytical and Monte Carlo simulation pricing approaches. Chooser, Barrier, Look-back, and Asian choices are the exotic alternatives discussed in our article.

Prompt: Build and evaluate 'Exotic options pricing in continuous time with Monte Carlo simulations' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
