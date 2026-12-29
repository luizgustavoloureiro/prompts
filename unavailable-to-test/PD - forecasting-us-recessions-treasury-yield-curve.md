# PD - forecasting-us-recessions-treasury-yield-curve (2026)

Paper: https://doi.org/10.54254/2754-1169/2026.ab39237

Paper claim (abstract/summary, unproven until replicated): This paper examines the predictive power of the US Treasury yield curve for economic recessions using monthly data from September 1981 to September 2025. Two term spreads — the 10-year minus 3-month and the 10-year minus 2-year spreads — are compared within a binary Logit framework across forecast horizons of 3, 6, 12, 18, and 24 months. The results confirm that a lower term spread is associated with a higher recession probability, with the relationship strengthening at longer horizons. The 10-year minus 3-month spread retains statistical significance after controlling for the federal funds rate, unemployment, and CPI inflation, whereas the 10-year minus 2-year spread does not. In-sample fit improves from near zero at the 3-month horizon to a pseudo-R² of 0.126 at 24 months. Both spreads produce elevated recession probabilities before the 1990–91, 2001, 2007–09, and 2020 recessions, thou

Prompt: Build and evaluate 'Forecasting US Recessions with the Treasury Yield Curve' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
