# PD - note-hedging-arch-stochastic-volatility-option-pricing-models (1998)

Paper: https://doi.org/10.1111/1467-9965.00049

Paper claim (abstract/summary, unproven until replicated): Recently, Duan (1995) proposed a GARCH option pricing formula and a corresponding hedging formula. In a similar ARCH‐type model for the underlying asset, Kallsen and Taqqu (1994) arrived at a hedging formula different from Duan's although they concur on the pricing formula. In this note, we explain this difference by pointing out that the formula developed by Kallsen and Taqqu corresponds to the usual concept of hedging in the context of ARCH‐type models. We argue, however, that Duan's formula has some appeal and we propose a stochastic volatility model that ensures its validity. We conclude by a comparison of ARCH‐type and stochastic volatility option pricing models.

Prompt: Build and evaluate 'A Note on Hedging in ARCH and Stochastic Volatility Option Pricing Models' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
