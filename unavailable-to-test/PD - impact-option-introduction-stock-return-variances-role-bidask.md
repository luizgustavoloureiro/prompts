# PD - impact-option-introduction-stock-return-variances-role-bidask (1997)

Paper: https://doi.org/10.1111/j.1540-6288.1997.tb00418.x

Paper claim (abstract/summary, unproven until replicated): The purpose of this paper is to examine changes in stock return variances following option introduction. The sample consists of National Market System stocks and employs both transaction returns and returns based on bid and ask quotes. Variances are decomposed into portions attributable to bid‐ask spreads, return autocorrelations, and intrinsic variances. Spreads play a negligible role in explaining variance changes. A generally positive component to short‐term autocorrelations falls following option introduction, increasing variances over short holding periods. Intrinsic variances fall prior to the October 1987 crash, but do not change after the crash with option introduction.

Prompt: Build and evaluate 'The Impact of Option Introduction on Stock Return Variances: The Role of Bid‐Ask Spreads, Return Autocorrelations, and Intrinsic Variances' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
