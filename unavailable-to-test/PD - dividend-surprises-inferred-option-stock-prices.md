# PD - dividend-surprises-inferred-option-stock-prices (1992)

Paper: https://doi.org/10.1111/j.1540-6261.1992.tb04675.x

Paper claim (abstract/summary, unproven until replicated): This paper introduces a new method to measure the unexpected component of dividend announcements. While measures used previously were based on various arbitrary models of dividend expectations, our suggested method compares the reaction of stock and option prices to dividend announcements. Our measure is compared to commonly used model‐based measures, to a Box‐Jenkins time‐series‐based measure, and to a Value‐Line Investor Survey ‐based measure of dividend surprises. The new measure is more highly correlated with the market's reaction to the announcements than are alternative measures of dividend surprises. The new measure is also shown to be insensitive to the extent to which the options used to identify unexpected dividend announcements are in‐ or out‐of‐the‐money.

Prompt: Build and evaluate 'Dividend Surprises Inferred from Option and Stock Prices' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
