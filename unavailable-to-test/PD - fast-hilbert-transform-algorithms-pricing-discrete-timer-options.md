# PD - fast-hilbert-transform-algorithms-pricing-discrete-timer-options (2015)

Paper: https://doi.org/10.1142/s0219024915500466

Paper claim (abstract/summary, unproven until replicated): Timer options are barrier style options in the volatility space. A typical timer option is similar to its European vanilla counterpart, except with uncertain expiration date. The finite-maturity timer option expires either when the accumulated realized variance of the underlying asset has reached a pre-specified level or on the mandated expiration date, whichever comes earlier. The challenge in the pricing procedure is the incorporation of the barrier feature in terms of the accumulated realized variance instead of the usual knock-out feature of hitting a barrier by the underlying asset price. We construct the fast Hilbert transform algorithms for pricing finite-maturity discrete timer options under different types of stochastic volatility processes. The stochastic volatility processes nest some popular stochastic volatility models, like the Heston model and 3/2 stochastic volatility mod

Prompt: Build and evaluate 'FAST HILBERT TRANSFORM ALGORITHMS FOR PRICING DISCRETE TIMER OPTIONS UNDER STOCHASTIC VOLATILITY MODELS' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
