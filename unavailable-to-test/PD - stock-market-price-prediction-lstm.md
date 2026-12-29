# PD - stock-market-price-prediction-lstm (2025)

Paper: https://doi.org/10.65521/ijacte.v14i1.206

Paper claim (abstract/summary, unproven until replicated): Predicting stock prices is a challenging task because of the volatility and indeterminacy of financial markets. Machine learning algorithms are capable of efficiently processing historical data, extracting patterns, and predicting future stock prices. This paper presents the implementation of the Long Short-Term Memory (LSTM) model for forecasting stock prices, after a detailed comparison with Recurrent Neural Networks (RNN) and Convolutional Neural Networks (CNN). The research demonstrated that LSTM outperformed RNN and CNN with minimal loss and maximum accuracy. It is the capability of LSTM to grasp long-term dependencies and sequential patterns in time series data, which facilitated the improved results. The dataset is taken from Yahoo Finance. The study would be valuable for investors and analysts.

Prompt: Build and evaluate 'Stock Market Price Prediction Using LSTM' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
