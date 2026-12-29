# PD - pricing-exotic-options-under-high-order-markovian-regime (2007)

Paper: https://doi.org/10.1155/2007/18014

Paper claim (abstract/summary, unproven until replicated): We consider the pricing of exotic options when the price dynamics of the underlying risky asset are governed by a discrete-time Markovian regime-switching process driven by an observable, high-order Markov model (HOMM). We assume that the market interest rate, the drift, and the volatility of the underlying risky asset's return switch over time according to the states of the HOMM, which are interpreted as the states of an economy. We will then employ the well-known tool in actuarial science, namely, the Esscher transform to determine an equivalent martingale measure for option valuation. Moreover, we will also investigate the impact of the high-order effect of the states of the economy on the prices of some path-dependent exotic options, such as Asian options, lookback options, and barrier options.

Prompt: Build and evaluate 'Pricing Exotic Options under a High-Order Markovian Regime Switching Model' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
