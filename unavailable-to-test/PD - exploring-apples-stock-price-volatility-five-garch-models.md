# PD - exploring-apples-stock-price-volatility-five-garch-models (2022)

Paper: https://doi.org/10.26689/pbes.v5i5.4322

Paper claim (abstract/summary, unproven until replicated): The financial market is the core of national economic development, and stocks play an important role in the financial market. Analyzing stock prices has become the focus of investors, analysts, and people in related fields. This paper evaluates the volatility of Apple Inc. (AAPL) returns using five generalized autoregressive conditional heteroskedasticity (GARCH) models: sGARCH with constant mean, GARCH with sstd, GJR-GARCH, AR(1) GJR-GARCH, and GJR-GARCH in mean. The distribution of AAPL’s closing price and earnings data was analyzed, and skewed student t-distribution (sstd) and normal distribution (norm) were used to further compare the data distribution of the five models and capture the shape, skewness, and loglikelihood in Model 4 – AR(1) GJR-GARCH. Through further analysis, the results showed that Model 4, AR(1) GJR-GARCH, is the optimal model to describe the volatility of the retu

Prompt: Build and evaluate 'Exploring Apple’s Stock Price Volatility Using Five GARCH Models' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
