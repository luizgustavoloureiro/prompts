# PD - esg-investing-graham-doddsville (2013)

Paper: https://doi.org/10.1111/jacf.12024

Paper claim (abstract/summary, unproven until replicated): The author describes how and why the world's best “business value investors” have long incorporated environmental, social, and governance (ESG) considerations into their investment decision‐making. As the main source of value in companies has increasingly shifted from tangible to intangible assets, many followers of Graham & Dodd have delivered exceptional investment results by taking an “earnings‐power” approach to identifying high‐quality businesses—businesses with enduring competitive advantages that are sustained through significant ongoing investment in their core capabilities and, increasingly, their important non‐investor “stakeholders.” While the ESG framework may be relatively new, it can be thought of as providing a lens through which to view the age‐old issue of “quality.” Graham & Dodd's 1934 classic guide to investing, Security Analysis , and Phil Fisher's 1958 bestseller, C

Prompt: Build and evaluate 'ESG Investing in Graham & Doddsville' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
