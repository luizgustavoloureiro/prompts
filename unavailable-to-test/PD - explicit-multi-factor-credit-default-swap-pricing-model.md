# PD - explicit-multi-factor-credit-default-swap-pricing-model (2008)

Paper: https://doi.org/10.1017/s0022109000002775

Paper claim (abstract/summary, unproven until replicated): With the recent significant growth in the single-name credit default swap (CDS) market has come the need for accurate and computationally efficient models to value these instruments. While the model developed by Duffie, Pan, and Singleton (2000) can be used, the solution is numerical (solving a series of ordinary differential equations) rather than explicit. In this paper, we provide an explicit solution to the valuation of a credit default swap when the interest rate and the hazard rate are correlated by using the “change of measure” approach and solving a bivariate Riccati equation. CDS transaction data for the period 2/15/2000 through 4/8/2003 for 60 firms are used to test both the goodness of fit of the model and provide estimates of the influence of economic variables in the market for credit-risky bonds.

Prompt: Build and evaluate 'An Explicit, Multi-Factor Credit Default Swap Pricing Model with Correlated Factors' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
