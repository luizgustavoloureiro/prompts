# PD - stock-market-returns-gdp-news (2020)

Paper: https://doi.org/10.1177/0148558x20913418

Paper claim (abstract/summary, unproven until replicated): What is the link between stock returns and news about economic growth? Using consensus forecasts from the Philadelphia Fed’s Survey of Professional Forecasters, I find that the univariate association between stock returns and gross domestic product (GDP) growth forecast surprises is indistinguishable from zero. Although consistent with prior macro-finance research, this phenomenon is intriguing if one believes that the stock market should move in sync with the economy. I consider two non–mutually exclusive hypotheses for this puzzling phenomenon. The first hypothesis is that GDP growth forecast surprises are correlated with offsetting cash flow news and discount rate news. The second hypothesis is that GDP growth forecast surprises measure news about economic growth with noise. I extract a measure of market-level discount rate news using accounting data and find evidence consistent with 

Prompt: Build and evaluate 'Stock Market Returns and GDP News' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
