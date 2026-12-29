# PD - company-attributes-cross-section-stock-returns-india (2008)

Paper: https://doi.org/10.1177/097324700800400210

Paper claim (abstract/summary, unproven until replicated): Beta is a widely accepted measure of systematic risk. While early tests in international markets and the Indian stock market found that beta was able to explain variations in return, subsequent studies found that other variables were also important. This paper relates stock returns to the underlying behaviour of beta and five company attributes size, earnings yield, cash earnings yield, dividend yield and book to market ratio. Analysis of 158 stocks listed on the Bombay stock exchange from 1991–2002 and sub periods shows that stock returns are influenced by other variables in addition to the market factor. Beta was positively related to returns while size, E/P, D/P and B/M were negatively related to returns. The study indicates that risk is probably multidimensional and that significant factors vary with the period chosen for empirical analysis.

Prompt: Build and evaluate 'Company Attributes and Cross Section of Stock Returns in India' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
