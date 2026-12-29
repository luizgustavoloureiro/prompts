# PD - pricing-european-options-stochastic-volatility-under-minimal-entropy (2015)

Paper: https://doi.org/10.1017/s0956792515000510

Paper claim (abstract/summary, unproven until replicated): In this paper, a closed-form pricing formula in the form of an infinite series for European call options is derived for the Heston stochastic volatility model under a chosen martingale measure. Given that markets with the stochastic volatility are incomplete, there exists a number of equivalent martingale measures and consequently investors face a problem of making a choice of appropriate measure when they price options. The one we adopt here is the so-called minimal entropy martingale measure shown to be related to the expected utility maximization theory (Frittelli 2000 Math. Finance 10 (1), 39–52) and the financial rationality for choosing this measure will be further illustrated in this paper. A great advantage of our newly-derived pricing formula is that the convergence of the solution in series form can be proved theoretically; such a proof of the convergence is also complemented b

Prompt: Build and evaluate 'Pricing European options with stochastic volatility under the minimal entropy martingale measure' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
