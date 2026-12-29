# PD - unifying-rule-induction-rule-refinementtowards-discovering-anomaly-gra (1994)

Paper: https://doi.org/10.1002/j.1099-1174.1994.tb00061.x

Paper claim (abstract/summary, unproven until replicated): This paper discusses a framework for refining an initial object‐level rule base with a rule induction to learn meta‐level rules which find a data set applicable to an object‐level rule. A rule induction process such as ID3 tries to learn meta‐level rules and classifies given training data sets into positive data sets and negative ones. The rule refinement process tries to refine an initial object‐level rule base on classified data sets by using four refinement strategies. Unifying these two processes, one can obtain a refined object‐level rule base with high performance where a meta‐level rule selects a data set applicable to it. In order to evaluate the framework, an experiment on real Japanese stock price data shows that a refined object‐level rule base, which comes from the initial object‐level rule base for representing Granville's Law, has a performance beyond that of the average st

Prompt: Build and evaluate 'Unifying Rule Induction and Rule Refinement—Towards Discovering Anomaly from Granville's Law in a Stock Market Technical Analysis' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
