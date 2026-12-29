# PD - pricing-average-options-jump-diffusion-processes-uncertain-volatility (2017)

Paper: https://doi.org/10.1142/s2424786317500050

Paper claim (abstract/summary, unproven until replicated): The pricing equations of the average options with jump diffusion processes can be formulated as two-dimensional partial integro-differential equations (PIDEs). In the uncertain volatility model, for options with non-convex and non-concave payoffs, such as the butterfly spread, the PIDEs are nonlinear. We use the semi-Lagrangian method to reduce the two-dimensional nonlinear PIDE to a one-dimensional nonlinear PIDE along the trajectory of the average price, and use a Newton-type iteration to guarantee the convergence of the discrete solution to the viscosity solution. Monotonicity and stability as well as the convergence results are derived. Numerical tests of convergence for a variety of cases, including average butterfly spread and ordinary butterfly spread, are presented.

Prompt: Build and evaluate 'The pricing of average options with jump diffusion processes in the uncertain volatility model' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
