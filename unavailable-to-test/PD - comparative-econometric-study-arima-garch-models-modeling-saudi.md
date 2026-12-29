# PD - comparative-econometric-study-arima-garch-models-modeling-saudi (2026)

Paper: https://doi.org/10.15407/economyukr.2026.08.053

Paper claim (abstract/summary, unproven until replicated): This article examines the volatility dynamics of the daily adjusted closing prices of Saudi Aramco (SAOC) shares using a hybrid econometric framework that combines ARIMA and CS-GARCH models. Financial time series are typically characterized by volatility clustering, conditional heteroskedasticity, and asymmetric responses to shocks, which limit the effectiveness of purely linear models. To address these challenges, this research applies an ARIMA(2,1,2) model to capture linear dependencies in the conditional mean and a CS-GARCH (0,1) specification to model time-varying conditional variance and decompose volatility into short-run and long-run components. Using data spanning January 2, 2022, to May 8, 2025 (834 observations), the results show that the series is integrated of order one and exhibits significant heteroskedasticity. After model comparison involving more than 750 GARCH-type spec

Prompt: Build and evaluate 'A COMPARATIVE ECONOMETRIC STUDY OF ARIMA-GARCH MODELS IN MODELING SAUDI ARAMCO STOCK VOLATILITY' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
