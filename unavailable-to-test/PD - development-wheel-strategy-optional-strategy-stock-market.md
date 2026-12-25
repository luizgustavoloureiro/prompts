# PD - development-wheel-strategy-optional-strategy-stock-market (2025)

Paper: https://doi.org/10.25264/2311-5149-2025-39(67)-185-192

Paper claim (abstract/summary, unproven until replicated): The article explores the theoretical and practical aspects of implementing «The Wheel Strategy» in the modern stock market. It is established that the Wheel strategy is one of the most popular options strategies, allowing investors to generate regular income through premiums. The study presents a procedural mechanism for the sequential implementation of the Wheel strategy through a two-phase process that integrates the selling of Covered Calls and Cash-Secured Puts. Recommendations are provided for implementing the Wheel strategy into the investment activities of Ukrainian investors to minimize risks and optimize capital management. The advantages and risks of this options strategy are identified. It is determined that the primary markers of the Wheel strategy include: thorough stock selection; proper adaptation to current market realities; understanding capital formation nuances and ris

Prompt: Build and evaluate 'DEVELOPMENT OF THE WHEEL STRATEGY OPTIONAL STRATEGY IN THE STOCK MARKET' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
