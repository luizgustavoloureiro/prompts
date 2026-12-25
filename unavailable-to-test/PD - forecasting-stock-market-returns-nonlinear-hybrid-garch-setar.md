# PD - forecasting-stock-market-returns-nonlinear-hybrid-garch-setar (2024)

Paper: https://doi.org/10.31384/jisrmsse/2024.22.1.2

Paper claim (abstract/summary, unproven until replicated): Forecasting stock market returns is a valuable tool for investors seeking to enhance their gains in stock trading. Predicting stock prices proves to be a formidable endeavor due to its substantial volatility, non-linear characteristics trends, and responsiveness to multifaceted variables, including economic conditions, market trends, seasonality, and sentiment. Despite these complexities, non-linear methodologies like threshold time series and conditional heteroscedasticity models are underutilized. This study aims to assess the predictive capabilities of a hybrid GARCH-SETAR model in the context of stock market returns, encompassing both Islamic and conventional stocks listed on the Pakistan Stock Exchange. The Islamic and conventional stock markets in Pakistan represented by KMI-30, KSE-30 and KSE-100 selected contain daily data from January, 2012 till June, 2023. After the confirmatio

Prompt: Build and evaluate 'Forecasting the Stock Market Returns Using nonlinear hybrid GARCH-SETAR model' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
