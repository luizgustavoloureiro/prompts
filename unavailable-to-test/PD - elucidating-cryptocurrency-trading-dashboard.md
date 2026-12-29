# PD - elucidating-cryptocurrency-trading-dashboard (2023)

Paper: https://doi.org/10.11113/ijic.v13n1.391

Paper claim (abstract/summary, unproven until replicated): With the rise of interest in cryptocurrency in the recent decade, an ocean of financial news data has surfaced in articles, tweets, and even Reddit posts. Due to the sheer volume, it is not practical for the casual trader to read through all these news sources manually. However, only going through one or two sources alone may result in receiving biased information, or no useful information at all. With the current rise in cryptocurrency, accurately predicting market trends becomes highly beneficial to the user, providing a major opportunity for lower-income households to have a higher chance of profiting and living a substantially more comfortable lifestyle. In this study, a developer's API key was obtained for three news sources to scrape financial news from. Then, the TensorFlow Keras model and Gensim model's doc2vec NLP tool were utilized to process the data scraped online. The data i

Prompt: Build and evaluate 'Elucidating Cryptocurrency with Trading Dashboard' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
