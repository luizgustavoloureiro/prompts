# PD - price-discovery-analysis-oil-futures-market-view-interaction (2012)

Paper: https://doi.org/10.4028/www.scientific.net/amr.433-440.4366

Paper claim (abstract/summary, unproven until replicated): Whether oil futures market can perform price discovery function well is very important in global economics and energy markets. The interaction between oil spot and futures prices exists due to intraday information transfer and arbitrage trading. However, the traditional methods used in price discovery analysis ignore the interaction, and thus introduce the biased conclusions. This paper uses simultaneous equation analyze the interaction effect between oil spot and futures returns, estimates the model by the method of modified identification through heteroskedasticity (modified ITH) and examines price discovery function of oil futures markets. Using weekly spot and futures prices of Brent crude oil, gas oil and heating oil between Feb 12, 1999 and Jan 30, 2009, the results suggest oil futures return will affect the corresponding oil spot return. The unidirectional interaction exists. This

Prompt: Build and evaluate 'Price Discovery Analysis of Oil Futures Market: A View of Interaction Effect' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
