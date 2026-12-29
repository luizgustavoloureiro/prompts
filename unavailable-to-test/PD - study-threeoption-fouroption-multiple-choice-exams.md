# PD - study-threeoption-fouroption-multiple-choice-exams (1988)

Paper: https://doi.org/10.2134/jae1988.0101

Paper claim (abstract/summary, unproven until replicated): Developing exams that are efficient in construction time, reliable, and valid is a common problem for instructors. The objectives of this study were to determine differences in exam reliability, difficulty, and student evaluations when three‐option or four‐option multiple choice questions were used. The author's introductory soil science class was given three‐option multiple choice exams in the fall of 1986 (F86) and four‐option items in the winter of 1987 (W87). During the fall of 1987 (F87) students were given both three‐ and four‐option items. Comparisons made between the F86 and W87 exams indicated that in some instances, when a fourth option was added to the three‐option items, the exams became more difficult. Reliability was similar between exams in F86 and W87. Standard errors were smaller with the four‐options exams. In all cases the four‐option exams had more questions with the 

Prompt: Build and evaluate 'A study of three‐option and four‐option multiple choice exams' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
