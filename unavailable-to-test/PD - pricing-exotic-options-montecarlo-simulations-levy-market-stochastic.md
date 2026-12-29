# PD - pricing-exotic-options-montecarlo-simulations-levy-market-stochastic (2003)

Paper: https://doi.org/10.1142/s0219024903002249

Paper claim (abstract/summary, unproven until replicated): Recently, stock price models based on Lévy processes with stochastic volatility were introduced. The resulting vanilla option prices can be calibrated almost perfectly to empirical prices. Under this model, we will price exotic options, like barrier, lookback and cliquet options, by Monte–Carlo simulation. The sampling of paths is based on a compound Poisson approximation of the Lévy process involved. The precise choice of the terms in the approximation is crucial and investigated in detail. In order to reduce the standard error of the Monte–Carlo simulation, we make use of the technique of control variates. It turns out that there are significant differences with the classical Black–Scholes prices.

Prompt: Build and evaluate 'THE PRICING OF EXOTIC OPTIONS BY MONTE–CARLO SIMULATIONS IN A LÉVY MARKET WITH STOCHASTIC VOLATILITY' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
