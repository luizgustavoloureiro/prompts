# PD - modelling-time-varying-volatility-garch-models-evidence-indian (2022)

Paper: https://doi.org/10.12688/f1000research.124998.2

Paper claim (abstract/summary, unproven until replicated): Background: In this study, we examined the volatility of the Indian stock market from 2008 to 2021. Owing to the financial crisis, volatility forecasting of the Indian stock market has become crucial for economic and financial analysts. An empirical study of the returns of the NSE indices revealed an autoregressive conditional heteroskedastic trend in the Indian stock market. Methods: Using GARCH 1, 1 (generalized autoregressive conditional heteroskedasticity) and FIGARCH (fractionally integrated GARCH), we examine investor behaviour and the persistence of long-term volatility. Results: The empirical findings of the estimated models suggest that shocks persist for a long time in NSE returns. Furthermore, bad news has a greater impact on stock volatility than good news. The return on assets is stable but highly volatile, even though the Indian economy has experienced the global crash to s

Prompt: Build and evaluate 'Modelling time-varying volatility using GARCH models: evidence from the Indian stock market' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
