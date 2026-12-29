# PD - analysis-long-term-bond-yields-deviations-covered-interest (2024)

Paper: https://doi.org/10.3390/jrfm17030117

Paper claim (abstract/summary, unproven until replicated): In this study, the impact of arbitrage resulting from Covered Interest Parity (CIP) deviations on Korea’s long-term interest rates was analyzed, utilizing Vector Error Correction (VEC) models for Granger Causality and Impulse Response Function analyses. This analysis covered the period from February 2002 to September 2023, with a comparative analysis of the periods before and after the Global Financial Crisis (GFC). The Granger Causality analysis indicated that changes in the swap basis reflecting CIP deviation presented a significant Granger causal relationship with the variations in domestic long-term interest rates. Notably, in the post-GFC period, when CIP deviations were relatively pronounced, the incentives for arbitrage trading exhibited a stronger leading effect in terms of inducing changes in domestic long-term interest rates. The Impulse Response Function analysis showed that d

Prompt: Build and evaluate 'Analysis of Long-Term Bond Yields Using Deviations from Covered Interest Rate Parity' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
