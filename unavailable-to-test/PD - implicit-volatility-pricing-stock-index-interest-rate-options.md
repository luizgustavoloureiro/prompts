# PD - implicit-volatility-pricing-stock-index-interest-rate-options (1994)

Paper: https://doi.org/10.1108/eb018477

Paper claim (abstract/summary, unproven until replicated): The Black‐Scholes (B‐S) model in its various formulations has been the mainstay paradigm on option pricing since its basic formulation in 1973. The model has generally been proven empirically robust, despite the well documented empirical evidence of mispricing deep‐in‐the‐money, deep out‐of‐the‐money and, occasionally, at‐the‐money options with near maturities [see Galai (1983)]. Research on explaining the observed pricing anomalies has focused on the variance of the return of the underlying asset, which, in the case of the B‐S model, is assumed to remain invariant over time. The variance term is not directly observable, leading researchers to speculate that pricing discrepancies may be caused by misspecification of this variable. More specifically, interest in the volatility variable has centered about the implied standard deviation (ISD).

Prompt: Build and evaluate 'Implicit Volatility and the Pricing of Stock Index and Interest Rate Options in US Markets' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
