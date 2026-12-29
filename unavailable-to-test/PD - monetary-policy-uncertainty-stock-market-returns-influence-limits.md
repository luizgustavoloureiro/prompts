# PD - monetary-policy-uncertainty-stock-market-returns-influence-limits (2020)

Paper: https://doi.org/10.1108/sef-04-2020-0102

Paper claim (abstract/summary, unproven until replicated): Purpose This paper aims to examine the impact that monetary policy uncertainty (MPU) has on stock market returns by taking into account limits to arbitrage and the economic cycle. Design/methodology/approach Using four news-based MPU measures, regression models have been applied in this study over a sample period from January 1985 to March 2020. The limits to arbitrage have been considered by taking Russell 1000 Value, Russell 1000 Growth, Russell 2000 Value and Russell 2000 Growth indices, and business cycles were established following the National Bureau of Economic Research. Findings A negative MPU impact on stock returns has been found. In particular, the most subjective and difficult to arbitrate stocks have been more sensitive to MPU. However, it could not be concluded that MPU has a greater or lesser impact on stock returns depending on the economic cycle. Practical implications T

Prompt: Build and evaluate 'Monetary policy uncertainty and stock market returns: influence of limits to arbitrage and the economic cycle' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
