# PD - hedging-strategies-ktb-futures (2002)

Paper: https://doi.org/10.1108/jdqs-02-2002-b0002

Paper claim (abstract/summary, unproven until replicated): This study explores hedging strategies that use the KTB futures to hedge the price risk of the KTB spot portfolio. The study establishes the price sensitivity, risk-minimization, bivariate GARCH (1,1) models as hedging models, and analyzes their hedging performances. The sample period covers from September 29, 1999 to September 18, 2001. Time-matched prices at 11:00 (11:30) of the KTB futures and spot were used in the analysis. The most important findings may be summarized as follows. First, while the average hedge ration of the price sensitivity model is close to one, both the risk-minimization and GARCH model exhibit hedge ratios that are substantially lower than one. Hedge ratios tend to be greater for daily data than for weekly data. Second, for the daily in-sample data, hedging effectiveness is the highest for the GARCH model with time-varying hedge ratios, but the risk-minimization

Prompt: Build and evaluate 'Hedging Strategies with the KTB Futures' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
