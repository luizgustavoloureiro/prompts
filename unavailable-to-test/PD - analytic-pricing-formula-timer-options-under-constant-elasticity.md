# PD - analytic-pricing-formula-timer-options-under-constant-elasticity (2023)

Paper: https://doi.org/10.3934/math.2024121

Paper claim (abstract/summary, unproven until replicated): Timer options, which were first introduced by Société Générale Corporate and Investment Banking in 2007, are financial securities whose payoffs and exercise are determined by a random time associated with the accumulated realized variance of the underlying asset, unlike vanilla options exercised at the prescribed maturity date. In this paper, taking account of the correlation between the underlying asset price and volatility, we investigate the pricing of timer options under the constant elasticity of variance (CEV) model, proposed by Cox and Ross [ 10 ] , taking advantage of the approach of asymptotic analysis. Additionally, we validate the pricing precision of the approximate formula for timer options using the Monte Carlo method. We conduct numerical experiments based on our corrected prices and analyze price sensitivities concerning various model parameters, with a focus on the value

Prompt: Build and evaluate 'An analytic pricing formula for timer options under constant elasticity of variance with stochastic volatility' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
