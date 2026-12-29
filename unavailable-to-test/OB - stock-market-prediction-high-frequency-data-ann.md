# OB - stock-market-prediction-high-frequency-data-ann (2021)

Paper: https://doi.org/10.9734/ajrcos/2021/v10i230241

Paper claim (abstract/summary, unproven until replicated): A stock market is a place where company shares are traded to the stockbrokers. Stock price prediction is one of the most challenging problems as a high level of accuracy is the key factor in predicting a stock market. Many methods are used to predict the price in the stock market but none of those methods are proved as a consistently acceptable prediction tool due to its volatile nature. In this paper, we proposed Artificial Neural Network (ANN) technique because ANN can generalize and predict data after learning and analyzing from the initial inputs and their relationships. We used feed forward network and backward propagation algorithm to predict stock prices. In this paper, we introduced a method that can find out the future value of stock prices in a particular day based on some input using ANN back propagation algorithm.

Prompt: Build and evaluate 'Stock Market Prediction on High-Frequency Data Using ANN' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
