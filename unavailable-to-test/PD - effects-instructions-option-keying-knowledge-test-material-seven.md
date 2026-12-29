# PD - effects-instructions-option-keying-knowledge-test-material-seven (1978)

Paper: https://doi.org/10.1177/001316447803800108

Paper claim (abstract/summary, unproven until replicated): Seven formulas for scoring two-option test items are considered. Five of the formulas take into account variations in the number of items on which each of the two options is keyed as correct. The results of an experiment involving the seven scoring formulas are then presented. The dependent variables in the experiment were the scores obtained by applying the seven formulas to the responses of 180 students to a 100-item general psychology examination. The four independent variables were: proportion of total number of items on which option " a" was keyed as correct (P); whether or not examinees were told the proportion of " a" options keyed as correct (T); whether or not examinees were instructed to guess when in doubt about the correct answer (G); level of examinee's knowledge of the subject-matter of the test ( K). Statistical analysis revealed that variable P had a significant effect wi

Prompt: Build and evaluate 'Effects of Instructions, Option Keying, and Knowledge of Test Material on Seven Methods of Scoring Two-Option Items' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
