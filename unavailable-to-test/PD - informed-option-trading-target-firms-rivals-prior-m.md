# PD - informed-option-trading-target-firms-rivals-prior-m (2025)

Paper: https://doi.org/10.1002/fut.70011

Paper claim (abstract/summary, unproven until replicated): Utilizing a sample of 1899 M&A events from 1996 to 2020, we observe positive and significant abnormal trading volumes in the option market of target firms' rivals, particularly in out‐the‐money options. Our analysis further explores the underlying reasons for these patterns based on two major theories from existing literature: the acquisition probability theory, which suggests that rivals of target firms experience abnormal returns due to the increased likelihood of future acquisitions, and the collusion theory, which asserts that horizontal mergers lead to enhanced market power and, consequently, abnormal returns for rivals. Our findings support the acquisition probability theory.

Prompt: Build and evaluate 'Informed Option Trading of Target Firms' Rivals Prior to M&A Announcements' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
