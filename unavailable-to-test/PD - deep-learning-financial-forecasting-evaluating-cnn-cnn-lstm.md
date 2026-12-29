# PD - deep-learning-financial-forecasting-evaluating-cnn-cnn-lstm (2024)

Paper: https://doi.org/10.53935/jomw.v2024i4.1070

Paper claim (abstract/summary, unproven until replicated): Stock market forecasting is a complex yet crucial task in financial analytics, as accurate predictions can significantly aid investors, analysts, and policymakers in making informed decisions. Traditional statistical models such as ARIMA have long been employed for time-series forecasting; however, they often struggle with capturing the non-linearity and long-term dependencies inherent in financial data. In recent years, deep learning architectures have demonstrated remarkable advancements in stock price prediction, particularly Long Short-Term Memory (LSTM) networks for sequential modeling and Convolutional Neural Networks (CNNs) for feature extraction. While CNNs excel in capturing local patterns in financial time series, LSTMs are highly effective in learning long-term dependencies. However, limited research has systematically compared these architectures, especially in the context of

Prompt: Build and evaluate 'Deep Learning for Financial Forecasting: Evaluating CNN and CNN-LSTM in Indian Stock Market Prediction' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
