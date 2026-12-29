# PD - hybrid-information-mixing-module-stock-movement-prediction (2026)

Paper: https://doi.org/10.55041/ijcope.v2i4.395

Paper claim (abstract/summary, unproven until replicated): With the continuing active research on deep learning, research on stock price prediction using deep learning has been actively conducted in the financial industry. This paper proposes a method for predicting stock price movement using stock and news data. The stock market is affected by many variables; thus, market volatility should be considered for predicting stock price movement. Because stock markets are efficient, all kinds of information are quickly reflected in stock prices. We create a new fusion mix by combining price and text data features and propose a hybrid information mixing module designed using two map blocks for effective interaction between the two features. We extract the multimodal interaction between the time-series features of the price data and the semantic features of the text data. In this paper, a multilayer perceptron-based model, the hybrid information mixing 

Prompt: Build and evaluate 'Hybrid Information Mixing Module for Stock Movement Prediction' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
