# PD - analysts-forecasts-earnings-variability-option-pricing-empirical-evide (1988)

Paper: https://doi.org/10.2308/tar-4482557

Paper claim (abstract/summary, unproven until replicated): ABSTRACT: This study investigates empirical relations that are consistent with the hypothesis that variance in analysts' forecasts of earnings (i.e., disagreement among analysts) is useful as an ex ante measure of the market's aggregate uncertainty regarding a future earnings signal. We hypothesize and test for a positive association between the variance of analysts' forecasts and (1) the ex post magnitude of unexpected earnings. (2) the ex post variance of returns around the actual earnings announcement date. and (3) the average variance of return to maturity implied by prices of options maturing after the earnings announcement date. Our results generally confirm that the disagreement among analysts' earnings forecasts Is a useful Indicator of the market's aggregate uncertainty regarding future earnings announcements.

Prompt: Build and evaluate 'Analysts' Forecasts, Earnings, Variability, and Option Pricing: Empirical Evidence.' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
