# PD - options-protect-stock-portfolio-market-risk (2002)

Paper: https://doi.org/10.71207/ijas.v1i4.1582

Paper claim (abstract/summary, unproven until replicated): Options are one of the derivative financial instruments whose value is derived from the underlying asset's value. The underlying asset may be a common stock, a stock index, commodity futures contracts, or futures contracts on debt securities. However, evidence indicates that dealing in options dates back to the early sixteenth century AD. It is the result of many organizational innovations in the options trading mechanism introduced by the Chicago Board of Options Exchange in 1973, which coincided with the opening of the first market. An options regulator, options trading has seen explosive growth since then. The success of options as modern financial instruments was embodied in the opening of many options markets around the world. Changing the probability distribution of investment returns in common stocks is one of the most important advantages of dealing with options, in addition to p

Prompt: Build and evaluate 'Using options to protect a stock portfolio from market risk' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
