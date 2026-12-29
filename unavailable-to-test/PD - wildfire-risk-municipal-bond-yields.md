# PD - wildfire-risk-municipal-bond-yields (2025)

Paper: https://doi.org/10.1111/jori.70021

Paper claim (abstract/summary, unproven until replicated): Wildfires increased in frequency and severity over the past 30 years, raising the exposure of municipalities. We study whether municipal bond yields reflect wildfire risk and find that the municipal bond market begins pricing wildfire risk around 2000. A one‐standard‐deviation rise in wildfire risk leads to a 3.646 basis points increase in a bond's yield spread, increasing financing cost for affected communities. The effect on yield spreads disappears for maturities of less than 1 year or more than 15 years, supporting the view that wildfire risk is a medium‐term risk. When including measures of investor attention into our analysis, we find that investor attention is associated with an additional increase in yield spreads. Fire mitigation measures, on the other hand, are associated with a reduction in yield spreads, highlighting the benefits of wildfire risk management for municipal fina

Prompt: Build and evaluate 'Wildfire risk and municipal bond yields' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
