# PD - stock-price-prediction-major-technology-companies-machine-learning (2025)

Paper: https://doi.org/10.38124/ijisrt/25oct1245

Paper claim (abstract/summary, unproven until replicated): The stock market is inherently volatile and influenced by a multitude of dynamic, interrelated factors ranging from macroeconomic indicators and geopolitical events to investor sentiment and technological innovation. For investors and financial analysts, accurately predicting stock prices remains a persistent challenge, particularly in the technology sector, where companies like Apple, Microsoft, Google, and Netflix experience rapid growth, frequent innovation cycles, and high market sensitivity. This project applies machine learning to predict future stock prices for five major tech firms, which include Apple, Tesla, Amazon, Google, and Microsoft. Past stock price datasets available on Kaggle were used, and by leveraging historical adjusted closing prices alongside engineered inputs such as daily returns, moving averages, rolling volatility, and lagged values. We train and compare seque

Prompt: Build and evaluate 'Stock Price Prediction of Major Technology Companies Using Machine Learning' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
