# PD - nonparametric-tests-alternative-option-pricing-models-all-reported (1985)

Paper: https://doi.org/10.1111/j.1540-6261.1985.tb04967.x

Paper claim (abstract/summary, unproven until replicated): The tests reported here differ in several ways from those of most other papers testing option pricing models: an extremely large sample of observations of both trades and bid‐ask quotes is examined, careful consideration is given to discarding misleading records, nonparametric rather than parametric statistical tests are used, reported results are not sensitive to measurement of stock volatility, special care is taken to incorporate the effects of dividends and early exercise, a simple method is developed to test several option pricing formulas simultaneously, and the statistical significance and consistency across subsamples of the most important reported results are unusually high. The three key results are: (1) short‐maturity out‐of‐the‐money calls are priced significantly higher relative to other calls than the Black‐Scholes model would predict, (2) striking price biases relative to 

Prompt: Build and evaluate 'Nonparametric Tests of Alternative Option Pricing Models Using All Reported Trades and Quotes on the 30 Most Active CBOE Option Classes from August 23, 1976 through August 31, 1978' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
