# PD - capital-structure-priority-effects-durations-stock-bond-comovements (2022)

Paper: https://doi.org/10.1093/rapstu/raac003

Paper claim (abstract/summary, unproven until replicated): We show theoretically and empirically that the durations of corporate securities are monotonically related to their capital structure priority, with equity often having a negative duration. The magnitude of this effect increases with firm leverage. We use these insights to challenge existing results on stock-bond comovements and factor pricing. For example, though overlooked, higher leverage and lower priority reduce the correlation between corporate security and government bond returns, and these variables explain time-series and cross-sectional variation in correlations; traditional market model regressions significantly understate corporate bond betas; and regressions on standard term and default factors dramatically overstate interest rate and default risk. (JEL G12, G13)

Prompt: Build and evaluate 'Capital Structure Priority Effects in Durations, Stock-Bond Comovements, and Factor Pricing Models' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
