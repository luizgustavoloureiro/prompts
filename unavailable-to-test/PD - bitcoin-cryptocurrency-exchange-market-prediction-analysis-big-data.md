# PD - bitcoin-cryptocurrency-exchange-market-prediction-analysis-big-data (2023)

Paper: https://doi.org/10.54060/jieee.2023.64

Paper claim (abstract/summary, unproven until replicated): Due to economic uncertainty and the financial crisis of 2008, a desire for an unregulated currency arose, leading to the invention of Bitcoin. Using a pseudonym called Satoshi Nakamoto, Bitcoin was created in 2009, anonymously or by a group of unknown individuals. Since Bitcoin has been the most valuable cryptocurrency in recent years, its prices have fluctuated dramatically, making it difficult to predict their prices. Investors, businesses, risk managers, and market analysts can all benefit from being able to predict Bitcoin prices. By using the Bitcoin transaction data obtained from the Bitstamp website in this study, several different Machine Learning models are employed to determine the most accurate model for predicting Bitcoin prices. These models are based on 1-minute interval exchange rates in USD from January 1, 2012, to January 8, 2022. Analysis was performed primarily with Py

Prompt: Build and evaluate 'Bitcoin and Cryptocurrency Exchange Market Prediction and Analysis Using Big Data and Machine Learning Algorithms' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
