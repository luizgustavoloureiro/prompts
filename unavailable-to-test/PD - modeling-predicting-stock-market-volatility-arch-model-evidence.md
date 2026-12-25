# PD - modeling-predicting-stock-market-volatility-arch-model-evidence (2023)

Paper: https://doi.org/10.17102/bjbm.v6.2

Paper claim (abstract/summary, unproven until replicated): The stock market is widely known for its high degree of volatility, making it more challenging for individuals to accurately model and predict it in real-time. In an attempt to forecast the stock price and its volatility, investors, stock market analysts and academicians have been developing models for quite some time. One such model, the Autoregressive Conditional Heteroskedasticity (ARCH) model, developed by Engle (1982), has found wider applications in time series analysis where the central issue lies with the volatility clustering phenomenon. This paper employs the ARCH model as an econometric model to forecast volatility of the share price of three companies listed on the 2Royal Securities Exchange of Bhutan, namely Sherza Ventures Limited (SVL), Bhutan Insurance Limited (BIL), and Bhutan National Bank Limited (BNB). For this study, we statistically tested the time series share pric

Prompt: Build and evaluate 'Modeling and Predicting Stock Market Volatility using ARCH Model: Evidence from Bhutanese Stock Market' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
