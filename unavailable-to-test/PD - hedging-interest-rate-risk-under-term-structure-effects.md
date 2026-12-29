# PD - hedging-interest-rate-risk-under-term-structure-effects (1992)

Paper: https://doi.org/10.1111/j.1475-6803.1992.tb00118.x

Paper claim (abstract/summary, unproven until replicated): In this paper we investigate the use of the structured full rank model for hedging the balance sheet of a financial institution. Simulation results suggest that the optimal hedge is insensitive to changes in parameter estimates. In addition, we hedge a portfolio of Treasury bills using both the full information covariance matrix and the structured covariance matrix. We then contrast these results with those obtained from a duration‐based model. Empirical results suggest that the structured full rank model is generally more effective in hedging applications than either the full information model or duration‐based model.

Prompt: Build and evaluate 'HEDGING INTEREST RATE RISK UNDER TERM STRUCTURE EFFECTS: AN APPLICATION TO FINANCIAL INSTITUTIONS' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
