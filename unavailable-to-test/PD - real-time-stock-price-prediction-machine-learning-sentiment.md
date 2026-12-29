# PD - real-time-stock-price-prediction-machine-learning-sentiment (2025)

Paper: https://doi.org/10.56025/ijaresm.130425245

Paper claim (abstract/summary, unproven until replicated): Real-time Stock Price Prediction focuses on forecasting the next day’s closing stock price by leveraging sentiment analysis of stock news and applying natural language processing (NLP) techniques. This study integrates sentiment scores classified as positive, neutral, or negative from stock-related news articles with historical stock data to enhance prediction accuracy. The Long Short-Term Memory (LSTM) model, known for its effectiveness in handling sequential data, is employed for this purpose. The proposed approach involves collecting real-time stock news, preprocessing it using NLP to derive sentiment scores, and combining these scores with the stock’s historical closing prices. Sentiment analysis, a critical component, captures market sentiment, which significantly influences stock price movements. The LSTM model is trained on this enriched dataset to learn and predict patterns more 

Prompt: Build and evaluate 'Real Time Stock Price Prediction using Machine Learning and Sentiment Analysis' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
