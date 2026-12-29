# PD - new-model-pricing-quanto-credit-default-swaps (2019)

Paper: https://doi.org/10.1142/s0219024919500031

Paper claim (abstract/summary, unproven until replicated): We propose a new model for pricing quanto credit default swaps (CDS) and risky bonds. The model operates with four stochastic factors, namely: the hazard rate, the foreign exchange rate, the domestic interest rate, and the foreign interest rate, and allows for jumps-at-default in both the foreign exchange rate and the foreign interest rate. Corresponding systems of partial differential equations are derived similar to how this is done by Bielecki et al. [PDE approach to valuation and hedging of credit derivatives, Quantitative Finance 5 (3), 257–270]. A localized version of the Radial Basis Function partition of unity method is used to solve these four-dimensional equations. The results of our numerical experiments qualitatively explain the discrepancies observed in the marked values of CDS spreads traded in domestic and foreign economies.

Prompt: Build and evaluate 'NEW MODEL FOR PRICING QUANTO CREDIT DEFAULT SWAPS' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
