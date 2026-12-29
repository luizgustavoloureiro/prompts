# PD - explicitly-solvable-multiscale-stochastic-volatility-model-option-pric (2009)

Paper: https://doi.org/10.1002/fut.20390

Paper claim (abstract/summary, unproven until replicated): We introduce an explicitly solvable multiscale stochastic volatility model that generalizes the Heston model. The model describes the dynamics of an asset price and of its two stochastic variances using a system of three Ito stochastic differential equations. The two stochastic variances vary on two distinct time scales and can be regarded as auxiliary variables introduced to model the dynamics of the asset price. Under some assumptions, the transition probability density function of the stochastic process solution of the model is represented as a one‐dimensional integral of an explicitly known integrand. In this sense the model is explicitly solvable. We consider the risk‐neutral measure associated with the proposed multiscale stochastic volatility model and derive formulae to price European vanilla options (call and put) in the multiscale stochastic volatility model considered. We use 

Prompt: Build and evaluate 'An explicitly solvable multi‐scale stochastic volatility model: Option pricing and calibration problems' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
