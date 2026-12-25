# PD - forecasting-emerging-market-exchange-rates-foreign-equity-options (2002)

Paper: https://doi.org/10.1111/1475-6803.00023

Paper claim (abstract/summary, unproven until replicated): The use of derivatives to infer future exchange rates has long been a subject of interest in the international finance literature. With the recent currency crises in Mexico, Southeast Asia, and Brazil, work on exchange rate expectations in emerging markets is of particular interest. For some emerging markets, foreign equity options are the only liquid exchange‐traded derivatives with currency information embedded in their prices. Given that emerging markets sometimes undergo currency realignment with discrete jumps in their exchange rate, estimation of risk‐neutral probability density functions from foreign equity option data provides valuable evidence concerning market expectations. To illustrate the use of foreign equity options in estimating market beliefs, we consider Telmex options around the 1994 peso devaluation and find evidence that markets anticipated the change in the Mexican 

Prompt: Build and evaluate 'Forecasting Emerging Market Exchange Rates from Foreign Equity Options' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
