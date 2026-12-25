# PD - options-trading-extent-that-stock-prices-lead-future (2012)

Paper: https://doi.org/10.1111/j.1468-5957.2012.02293.x

Paper claim (abstract/summary, unproven until replicated): We examine the relation between options trading and the extent that stock prices lead future earnings information in the period 1998–2009. In a firm specific approach, we find that stock prices reflect future earnings information to a greater extent in firms’ post‐options‐listing period than in their pre‐options‐listing period. In a cross‐sectional setting, we find that stock prices of firms with readily available options trading reflect future earnings information more and earlier than those of firms without available options. In a sub‐sample containing only firms with listed options, we find that stock prices of firms with a high level of options trading volume reflect future earnings information more and earlier than those of firms with a low level of options trading volume. Findings in this study support the proposition that options trading results in more current information that is

Prompt: Build and evaluate 'Options Trading and the Extent that Stock Prices Lead Future Earnings Information' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
