# PD - stock-market-cryptocurrency-price-prediction (2024)

Paper: https://doi.org/10.48175/ijarsct-18340

Paper claim (abstract/summary, unproven until replicated): Financial market prediction has profound impacts on trading, investing, and risk management strategies. However, accurate forecasting of asset prices like stocks, cryptocurrencies, forex, and commodities remains challenging due to the complexity, noise, and non-stationarity in financial time series data. This project leverages machine learning to develop data-driven predictive models that can capture intricate patterns and provide actionable insights. Three distinct algorithms are explored - Moving Average Convergence Divergence (MACD) for next-day price forecasting, linear regression for next-day forecasting, and Long Short-Term Memory (LSTM) recurrent neural networks for predicting prices over a 1-week (7-day) horizon. Extensive historical data from major stock indices like S&P 500, NIFTY 50, top cryptocurrencies, forex currency pairs, and commodities are utilized for training and eval

Prompt: Build and evaluate 'Stock Market and Cryptocurrency Price Prediction' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
