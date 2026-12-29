# PD - option-pricing-jump-diffussion-model-random-volatility (2010)

Paper: https://doi.org/10.1108/15265941011092077

Paper claim (abstract/summary, unproven until replicated): Purpose Option pricing based on Black‐Scholes model is typically obtained under the assumption that the volatility of the return is a constant. The purpose of this paper is to develop a new method for pricing derivatives under the jump diffusion model with random volatility by viewing the call price as an expected value of a truncated lognormal distribution. Design/methodology/approach Using Taylor series expansion the call price under random volatility is expressed as a function of kurtosis of the observed volatility process and applied to various class of GARCH models. Findings A modified option pricing formula is developed for jump diffusion process model with random volatility. Originality/value The main contribution of the paper is the development of a kurtosis‐dependent option pricing formula for a jump diffusion model with random volatility.

Prompt: Build and evaluate 'Option pricing for jump diffussion model with random volatility' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
