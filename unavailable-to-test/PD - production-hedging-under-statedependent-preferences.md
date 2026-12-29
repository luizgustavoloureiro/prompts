# PD - production-hedging-under-statedependent-preferences (2011)

Paper: https://doi.org/10.1002/fut.20547

Paper claim (abstract/summary, unproven until replicated): This study examines the behavior of the competitive firm under output price uncertainty and state‐dependent preferences. When there is a futures market for hedging purposes, the firm's optimal production decision is independent of the output price uncertainty and of the state‐dependent preferences. If the futures contracts are unbiased, the firm's optimal futures position is an over‐hedge or an under‐hedge, depending on whether the firm is correlation averse or correlation loving, and on whether the output price is positively or negatively expectation dependent on the state variable. When the firm has access not only to the unbiased futures but also to fairly priced options, sufficient conditions are derived under which the firm's optimal hedge position includes both hedging instruments. This study thus establishes a hedging role of options, which is over and above that of futures, in th

Prompt: Build and evaluate 'Production and hedging under state‐dependent preferences' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
