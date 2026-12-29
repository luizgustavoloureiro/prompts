# PD - predicting-bitcoin-log-returns-comparative-analysis-machine-learning (2024)

Paper: https://doi.org/10.54254/2754-1169/2024.18625

Paper claim (abstract/summary, unproven until replicated): As the cryptocurrency market continues its rapid growth in both market value and trading volume, it has garnered significant attention. In response to this trend, this paper evaluates four machine learning models—Support Vector Regression (SVR), Random Forest (RF), Long Short-Term Memory (LSTM) networks, and Extreme Gradient Boosting (XGBoost)—to predict the log return of Bitcoin, one of the leading cryptocurrencies. The primary objective is to determine which model performs best in predicting Bitcoin's log return. During the research, the website Kaggle.com provides a solid database for all of the model-training processes and evaluations. Multiple experiments are then conducted to optimize each model's hyperparameters for maximum performance. Afterwards, in order to test whether models have learnt the features of data well, metrics like mean squared error (MSE), mean absolute error (MAE

Prompt: Build and evaluate 'Predicting Bitcoin Log Returns: A Comparative Analysis of Machine Learning Models' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
