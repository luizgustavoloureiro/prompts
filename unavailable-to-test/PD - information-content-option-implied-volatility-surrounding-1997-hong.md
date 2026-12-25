# PD - information-content-option-implied-volatility-surrounding-1997-hong (2007)

Paper: https://doi.org/10.1002/fut.20259

Paper claim (abstract/summary, unproven until replicated): This study examines the information conveyed by options and examines their implied volatility at the time of the 1997 Hong Kong stock market crash. The author determines the efficiency of implied volatility as a predictor of future volatility by comparing it to other leading indicator candidates. These include volume and open interest of index options and futures, as well as the arbitrage basis of index futures. Using monthly, nonoverlapping data, the study reveals that implied volatility is superior to those variables in forecasting future realized volatility. The study also demonstrates that a simple signal extraction model could have produced useful warning signals prior to periods of extreme volatility. These results indicate that the options market is highly efficient informationally. © 2007 Wiley Periodicals, Inc. Jrl Fut Mark 27:555–574, 2007

Prompt: Build and evaluate 'The information content of option implied volatility surrounding the 1997 Hong Kong stock market crash' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
