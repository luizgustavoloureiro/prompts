# PD - stock-market-prediction-lstm-model-news-social-media (2024)

Paper: https://doi.org/10.21015/vtse.v12i4.1949

Paper claim (abstract/summary, unproven until replicated): Accurately predicting future trends in stock market is essential for investors because it increases the chances of a successful investment in the market. However, making precise predictions is challenging due to stock market volatility and influence of external factors from news and social media. Although various machine and deep learning techniques have been used to predict stock markets, none of them have been evaluated for short and medium-term forecasting. Therefore, we propose time series prediction method called Long Short-Term Memory (LSTM) to forecast stock markets over the short and medium terms, utilizing data sets with external variables. The proposed model is compared with baseline models including Multilayer Perceptron (MLP), Support Vector Machine (SVM), and K-Nearest Neighbor (KNN). The external features are collected from the news and social media after preprocessing and 

Prompt: Build and evaluate 'Stock Market Prediction using LSTM Model on the News and Social Media Data' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
