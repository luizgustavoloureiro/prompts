# PD - social-media-aided-sentiment-analysis-stock-prediction (2019)

Paper: https://doi.org/10.35940/ijitee.a5062.129219

Paper claim (abstract/summary, unproven until replicated): In the stock market research, stock prediction is a challenging task due to its dynamic characteristic very similar to wealth of a nation and opinion about a stock. It is very difficult for the investor to buy or sell their stock because of noisy, chaotic properties of the stock data. Stock prediction mostly performed depends up on the numerical data obtained with technical measures or text data provided by the data sources as sentiments. A change in the fundamental measures obtained from exchange rate , gold price and crude oil price also determines the stock value. User generated contents of sentiments available in various social media like Twitter and News sites also play an important role for deciding the price of the stock. Most of the existing work deals any one of the measures technical measures or fundamental measures or sentiment measures for predicting the price of the stock. H

Prompt: Build and evaluate 'Social Media Aided Sentiment Analysis for Stock Prediction' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
