# PD - convertible-bond-valuation-empirical-test (1986)

Paper: https://doi.org/10.1111/j.1475-6803.1986.tb00435.x

Paper claim (abstract/summary, unproven until replicated): This research applies the options pricing model to the valuation of convertible bonds. A numeric algorithm is used to obtain theoretical values for a sample of 103 convertible bond issues. When market prices are compared with model valuations, the means are not significantly different, and 90 percent of model predictions are within 10 percent of market values. As a further test, the sample is divided on the basis of whether the model prices are (1) greater or (2) less than market prices. Returns are compared over a subsequent three‐year holding period. The results indicate that without risk adjustment, the returns for the subsample identified by the model as “undervalued” (model prices exceed market prices) are significantly greater than returns for the subsample identified by the model as “overvalued” (market prices exceed model prices).

Prompt: Build and evaluate 'CONVERTIBLE BOND VALUATION: AN EMPIRICAL TEST' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
