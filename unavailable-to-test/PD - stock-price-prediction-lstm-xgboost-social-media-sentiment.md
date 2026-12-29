# PD - stock-price-prediction-lstm-xgboost-social-media-sentiment (2025)

Paper: https://doi.org/10.47065/bits.v7i2.8284

Paper claim (abstract/summary, unproven until replicated): The influence of social media on financial markets is growing and motivates research on the predictive role of sentiment in stock price movements. Bank Negara Indonesia (BBNI) is part of the Danantara holding company, and BBNI's strategic position is an important indicator for measuring the performance of the broader financial ecosystem in Indonesia. This study analyzes the influence of social media sentiment on the stock price prediction of Bank Negara Indonesia (BBNI), which is part of the state-owned holding company Danantara. Historical market data is combined with sentiment indicators obtained from public conversations on X/Twitter. Daily sentiment features are then integrated with market variables, including OHLCV data, to form a combined dataset. Two machine learning approaches were employed: Long Short-Term Memory (LSTM) and Extreme Gradient Boosting (XGBoost). The results reveal

Prompt: Build and evaluate 'Stock Price Prediction Using LSTM and XGBoost with Social Media Sentiment' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
