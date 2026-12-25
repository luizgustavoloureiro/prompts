# PD - hybrid-deep-learning-based-stock-market-prediction-both (2020)

Paper: https://doi.org/10.35940/ijitee.d1505.029420

Paper claim (abstract/summary, unproven until replicated): Stock market is highly volatile and it is necessary for investors to have an accurate prediction of stock prices for a better profitability. Towards this need many methods have been proposed for stock market prediction with aim to provide a higher prediction accuracy. Current methods for stock market prediction are in two categories of machine learning and statistics based. Considering the need for accurate prediction in short term and long term, the merits of both methods must be combined for accurate prediction. This work proposes a hybrid deep learning approach for stock market prediction which combines the historic price-based trend forecasting along with stock market sentiments expressed in twitter to predict the stock price trend.

Prompt: Build and evaluate 'Hybrid Deep Learning Based Stock Market Prediction with both Sentiment and Historic Trend Data' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
