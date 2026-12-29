# PD - option-pricing-when-asset-returns-jump-interruptedly (2012)

Paper: https://doi.org/10.1002/asmb.1935

Paper claim (abstract/summary, unproven until replicated): This paper proposes an extension of Merton's jump‐diffusion model to reflect the time inhomogeneity caused by changes of market states. The benefit is that it simultaneously captures two salient features in asset returns: heavy tailness and volatility clustering. On the basis of an empirical analysis where jumps are found to happen much more frequently in risky periods than in normal periods, we assume that the Poisson process for driving jumps is governed by a two‐state on‐off Markov chain. This makes jumps happen interruptedly and helps to generate different dynamics under these two states. We provide a full analysis for the proposed model and derive the recursive formulas for the conditional state probabilities of the underlying Markov chain. These analytical results lead to an algorithm that can be implemented to determine the prices of European options under normal and risky states.

Prompt: Build and evaluate 'Option pricing when asset returns jump interruptedly' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
