# PD - net-equity-issuance-stock-returns-supply-side-perspective (2026)

Paper: https://doi.org/10.54254/2754-1169/2026.ld35998

Paper claim (abstract/summary, unproven until replicated): This paper asks whether firms with greater net equity issuance (NEI) subsequently earn lower stock returns. The underlying intuition is a market-timing one: firms may choose to sell more equity when market valuations are especially favorable, a setting that may also by followed by lower expected return. In a market where stock repurchases are economically material, gross equity issuance may overstate the effective equity supply facing investors. This paper defines NEI as stock issuance minus stock repurchases and scales it by lagged market capitalization to construct a standardized measure of net equity supply. Using a matched CRSP-Compustat sample of U.S. listed firms from 2010 to 2024, the study applies portfolio sorts and annual predictive regressions to examine the relation between NEI/ME and future stock returns. The estimates reveal a clear negative pattern: firms toward the upper 

Prompt: Build and evaluate 'Net Equity Issuance and Stock Returns: A Supply-Side Perspective on Equity Issuance and Market Timing' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
