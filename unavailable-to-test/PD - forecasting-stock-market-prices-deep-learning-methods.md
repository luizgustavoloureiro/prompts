# PD - forecasting-stock-market-prices-deep-learning-methods (2024)

Paper: https://doi.org/10.11591/ijece.v14i5.pp5601-5611

Paper claim (abstract/summary, unproven until replicated): The article focuses on enhancing stock market price prediction through artificial neural networks and machine learning. It underscores the significance of improving forecast accuracy by incorporating historical stock prices, macroeconomic indicators, news events, and technical indicators. Exploring deep learning principles, it delves into convolutional neural networks (CNN), recurrent neural networks (RNN), including long short-term memory (LSTM), and gated recurrent unit (GRU) modifications. This financial time series processing study covers data preprocessing, creating training/test sets, and selecting evaluation metrics. Results suggest promising applications for the developed forecasting models in stock markets, stressing the importance of considering various factors for precise forecasts in dynamic financial environments. Historical reserve data serves as the model foundation. Integ

Prompt: Build and evaluate 'Forecasting stock market prices using deep learning methods' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
