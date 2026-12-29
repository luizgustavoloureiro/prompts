# PD - forecasting-government-yield-curve-post-corona-pandemic (2021)

Paper: https://doi.org/10.29244/jmo.v11i3.33968

Paper claim (abstract/summary, unproven until replicated): The Indonesia government conducts several fiscal strategies to solve Revenue and Expenditure Budget (APBN)’s deficit due to corona pandemic by relaxation of APBN’s deficit policy, using surplus balance, upsizing loan and bond in domestic and valas currency. Upsizing or issuance a new Indonesian bon called SUN, would increase cost of rate is paid by government and its maturity that impacted to yield curve and risk of SUN. It has inspired this research to (1) investigate the determinant of yield curve due to shocks that occur in Indonesian macroeconomic during the pandemic (2) the impact of the pandemic on SUN’s risk and (3) the forecast of the yield curve in SUN after the pandemic using the VAR / VECM method. The reasearch used secondary data of bond yield from Indonesian Stock Market and imposed the effect of such as inflation, BI Rate, Kurs and foreign exchange that is taken from severa

Prompt: Build and evaluate 'Forecasting of Government Yield Curve in Post-Corona Pandemic' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
