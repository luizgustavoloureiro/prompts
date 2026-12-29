# PD - vulnerable-option-pricing-under-4-2-stochastic-volatility (2025)

Paper: https://doi.org/10.3390/axioms15010003

Paper claim (abstract/summary, unproven until replicated): In this paper, we study the pricing of vulnerable options, which are exposed to the option issuer’s default risk. We develop a pricing framework that integrates a reduced-form model for default risk with the 4/2 stochastic volatility model for the underlying asset. A feature of our model is the correlation between the issuer’s default intensity and the systematic component of the stochastic volatility. Using the characteristic function method and properties of the Grasselli transform, we derive an analytical pricing formula for a European vulnerable call option. Finally, we conduct numerical experiments to illustrate the impact of significant parameters, such as the recovery rate, default intensity, and the specific parameters of the 4/2 model. The results show that the 4/2 model component, which distinguishes it from the standard Heston model, has a significant effect on option prices.

Prompt: Build and evaluate 'Vulnerable Option Pricing Under the 4/2 Stochastic Volatility Model' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
