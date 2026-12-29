# PD - generic-decomposition-formula-pricing-vanilla-options-under-stochastic (2015)

Paper: https://doi.org/10.1155/2015/103647

Paper claim (abstract/summary, unproven until replicated): We obtain a decomposition of the call option price for a very general stochastic volatility diffusion model, extending a previous decomposition formula for the Heston model. We realize that a new term arises when the stock price does not follow an exponential model. The techniques used for this purpose are nonanticipative. In particular, we also see that equivalent results can be obtained by using Functional Itô Calculus. Using the same generalizing ideas, we also extend to nonexponential models the alternative call option price decomposition formula written in terms of the Malliavin derivative of the volatility process. Finally, we give a general expression for the derivative of the implied volatility under both the anticipative and the nonanticipative cases.

Prompt: Build and evaluate 'A Generic Decomposition Formula for Pricing Vanilla Options under Stochastic Volatility Models' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
