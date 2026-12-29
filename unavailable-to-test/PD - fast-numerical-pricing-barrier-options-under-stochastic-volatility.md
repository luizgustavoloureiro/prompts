# PD - fast-numerical-pricing-barrier-options-under-stochastic-volatility (2016)

Paper: https://doi.org/10.1137/15100504x

Paper claim (abstract/summary, unproven until replicated): In this paper, we prove the existence of an integral closed-form solution for pricing barrier options in both Heston and Bates frameworks. The option value depends on time, on the price, and on the volatility of the underlying asset, and it can be computed as the solution of a two-dimensional pricing partial integro-differential equation. The integral representation formula of the solution is derived by projection of the differential equation and exploiting the properties of the adjoint operator. We derive the expression of the fundamental solution (Green's function) necessary for the integral representation formula. The computation is based on the interpretation of the fundamental solution as the joint transition probability density function of the underlying asset price and variance and is obtained through Fourier inverse transform of a suitable conditional characteristic function. We 

Prompt: Build and evaluate 'Fast Numerical Pricing of Barrier Options under Stochastic Volatility and Jumps' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
