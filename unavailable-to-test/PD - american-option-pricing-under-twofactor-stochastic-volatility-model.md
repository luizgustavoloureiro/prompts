# PD - american-option-pricing-under-twofactor-stochastic-volatility-model (2025)

Paper: https://doi.org/10.1002/mma.11219

Paper claim (abstract/summary, unproven until replicated): This paper examines the pricing of American options within a two‐factor stochastic volatility framework, incorporating a stochastic long‐term mean, while accounting for transaction costs that introduce nonlinear effects on option values. These conditions lead to distinct four‐dimensional partial differential equations for both option holders and writers, derived from a dynamic hedging strategy. The equations are solved numerically using an explicit finite‐difference approach due to their high nonlinearity. Additionally, the study investigates the impact of transaction costs and conducts a sensitivity analysis on key parameters. The proposed methodology can be easily extended to price other option types in a multifactor stochastic volatility or stochastic interest rate setting with transaction costs.

Prompt: Build and evaluate 'American Option Pricing Under a Two‐Factor Stochastic Volatility Model With Nonlinear Exogenous Costs' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
