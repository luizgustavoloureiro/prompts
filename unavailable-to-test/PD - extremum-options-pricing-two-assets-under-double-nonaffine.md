# PD - extremum-options-pricing-two-assets-under-double-nonaffine (2023)

Paper: https://doi.org/10.1155/2023/1165629

Paper claim (abstract/summary, unproven until replicated): In this paper, we consider the pricing problem for the extremum options by constructing a double nonaffine stochastic volatility model. The joint characteristic function of the logarithm of two asset prices is derived by using the Feynman–Kac theorem and one‐order Taylor approximation expansion. The semiclosed analytical pricing formulas of the European extremum options including option on maximum and option on minimum of two underlying assets are derived by using measure change technique and Fourier transform approach. Some numerical examples are provided to analyze the pricing results of extremum options under affine model, nonaffine model, Black–Scholes model, and the influences of some model parameters on the option. Numerical results show that the analytical pricing formulas have higher computational efficiency and accuracy than those of Monte Carlo simulation method. Also, results 

Prompt: Build and evaluate 'Extremum Options Pricing of Two Assets under a Double Nonaffine Stochastic Volatility Model' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
