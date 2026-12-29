# PD - analysts-long-term-growth-forecasts-post-earnings-announcement (2022)

Paper: https://doi.org/10.1108/cafr-05-2022-0059

Paper claim (abstract/summary, unproven until replicated): Purpose This study examines the relation between the presence of analysts’ long-term growth (LTG) forecasts and the post-earnings-announcement drift (PEAD). Design/methodology/approach Using a sample of firm-quarters from 1995 to 2013, the author conducts various regression analyses. Findings The author finds that the magnitude of PEAD is significantly smaller for firms with LTG forecasts. The relationship holds after controlling for a wide range of explanatory variables for PEAD returns or for the presence of LTG forecasts. The author further investigates three nonexclusive hypotheses to explain this relationship. First, LTG forecasts may convey incremental value-relevant information that facilitates investors’ processing of short-term earnings information. Second, the presence of LTG forecasts may indicate superiority in analysts’ short-term forecast ability and identify firms with mor

Prompt: Build and evaluate 'Analysts’ long-term growth forecasts and the post-earnings-announcement drift' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
