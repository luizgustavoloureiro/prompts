# PD - stock-market-analysis (2024)

Paper: https://doi.org/10.55041/ijsrem28108

Paper claim (abstract/summary, unproven until replicated): The abstract aims to address the correlation between stock market movements and public sentiments expressed on Twitter. It delves into the utilization of sentiment analysis and supervised machine learning techniques to explore this connection. The study leverages Word2vec for textual representation, examining how shifts in stock prices align with sentiments expressed in tweets about specific companies. The investigation underscores the potential impact of positive news and social media sentiments on stock prices, emphasizing a demonstrated correlation between fluctuations in stock prices and sentiments conveyed in Twitter.- Keywords: Hashtag Collection, Data Collection, Real-Time Stock History Data, Positive Keywords, Negative Keywords, Polarity Computation, Sentiment Analysis , Sentiment Index Computation, Sentiment Discrepancy Index, Price Prediction, Yahoo Finance API

Prompt: Build and evaluate 'STOCK MARKET ANALYSIS' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
