# PD - when-crowd-crashes-market-consumer-complaints-informal-monitoring (2026)

Paper: https://doi.org/10.1108/cfri-08-2025-0575

Paper claim (abstract/summary, unproven until replicated): Purpose This study aims to investigate whether and how consumer complaints function as an informal monitoring force affecting stock price crash risk. Design/methodology/approach This research employs a two-way fixed effects model using a matched dataset of China A-share listed firms and complaint records from the “Black Cat Complaints” platform for 2019–2023. We further corroborate the findings through endogeneity tests and heterogeneity analyses. Findings Consumer complaints increase future stock price crash risk through three channels: external triggering, by attracting media coverage and investor attention; managerial bad-news hoarding, by reducing disclosure transparency and Management Discussion and Analysis specificity; and industry spillover, by diffusing negative signals to peer firms. Further analyses show that complaint frequency predicts crash risk more strongly than claimed m

Prompt: Build and evaluate 'When the crowd crashes the market: consumer complaints, informal monitoring, and stock price crash risk' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
