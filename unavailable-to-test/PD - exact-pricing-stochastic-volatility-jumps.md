# PD - exact-pricing-stochastic-volatility-jumps (2010)

Paper: https://doi.org/10.1142/s0219024910006042

Paper claim (abstract/summary, unproven until replicated): A stochastic volatility jump-diffusion model for pricing derivatives with jumps in both spot return and volatility underlying dynamics is presented. This model admits, in the spirit of Heston, a closed-form solution for European-style options. The structure of the model is also suitable to explicitly obtain the fair delivery price for variance swaps. To evaluate derivatives whose value does not admit a closed-form expression, a methodology based on an "exact algorithm", in the sense that no discretization of equations is required, is developed and applied to barrier options. Goodness of pricing algorithm is tested using DJ Euro Stoxx 50 market data for European options. Finally, the algorithm is applied to compute prices and Greeks for barrier options and to determine the fair delivery prices for variance swaps.

Prompt: Build and evaluate 'EXACT PRICING WITH STOCHASTIC VOLATILITY AND JUMPS' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
