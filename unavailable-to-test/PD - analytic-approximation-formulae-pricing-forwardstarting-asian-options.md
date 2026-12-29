# PD - analytic-approximation-formulae-pricing-forwardstarting-asian-options (2003)

Paper: https://doi.org/10.1002/fut.10070

Paper claim (abstract/summary, unproven until replicated): In this article we first identify a missing term in the Bouaziz, Briys, and Crouhy ( 1994 ) pricing formula for forward‐starting Asian options and derive the correct one. First, illustrate in certain cases that the missing term in their pricing formula could induce large pricing errors or unreasonable option prices. Second, we derive new analytic approximation formulae for valuing forward‐starting Asian options by adding the second‐order term in the Taylor series. We show that our formulae can accurately value forward‐starting Asian options with a large underlying asset's volatility or a longer time window for the average of the underlying asset prices, whereas the pricing errors for these options with the previously mentioned formula could be large. Third, we derive the hedge ratios for these options and compare their properties with those of plain vanilla options. © 2003 Wiley Periodic

Prompt: Build and evaluate 'Analytic approximation formulae for pricing forward‐starting Asian options' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
