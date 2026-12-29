# PD - increasingly-yield-curve-knowledge (2018)

Paper: https://doi.org/10.2478/sbe-2018-0032

Paper claim (abstract/summary, unproven until replicated): Abstract The paper examines the behaviour of the yield curve of the knowledge considered as production factor. The concepts of complementarity and substitutability among classical production factors are revisited in order to put the bases to analyse the special production factor (a species of the neo-production factors) namely knowledge. In this context, some distinctions are made between information and knowledge putting in view the added value of knowledge related to information. Some graphical construction and algebraic formalisms are convoked in order to better ground the final conclusions regarding the increasing nature of the knowledge yield curve in the knowledge-based society. The approach is preponderantly logic and conceptualized, trying to get general results which could then be tested, by other researchers, in order either to corroborate or to reject them.

Prompt: Build and evaluate 'On an Increasingly Yield Curve of Knowledge' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
