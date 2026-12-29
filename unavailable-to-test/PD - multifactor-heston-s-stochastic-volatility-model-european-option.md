# PD - multifactor-heston-s-stochastic-volatility-model-european-option (2019)

Paper: https://doi.org/10.1002/asmb.2462

Paper claim (abstract/summary, unproven until replicated): In this study, we extend the multiscale stochastic volatility model of [Fouque J‐P, Lorig MJ, SIAM J Financial Math. 2011;2(1):221‐254] by incorporating a slow varying factor of volatility. The resulting model can be viewed as a multifactor extension of the Heston model with two additional factors driving the volatility levels. An asymptotic analysis consisting of singular and regular perturbation expansions is developed to obtain an approximation to European option prices. We also find explicit expressions for some essential functions that are available only in integral formulas in the work of [Fouque J‐P, Lorig MJ, SIAM J Financial Math. 2011;2(1):221‐254]. This finding basically leads to considerable reduction in computational time for numerical calculation as well as calibration problems. An accuracy result of the asymptotic approximation is also provided. For numerical illustration,

Prompt: Build and evaluate 'Multifactor Heston's stochastic volatility model for European option pricing' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
