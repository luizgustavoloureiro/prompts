# PD - option-pricing-under-double-heston-model-approximative-fractional (2021)

Paper: https://doi.org/10.1155/2021/6634779

Paper claim (abstract/summary, unproven until replicated): We establish double Heston model with approximative fractional stochastic volatility in this article. Since approximative fractional Brownian motion is a better choice compared with Brownian motion in financial studies, we introduce it to double Heston model by modeling the dynamics of the stock price and one factor of the variance with approximative fractional process and it is our contribution to the article. We use the technique of Radon–Nikodym derivative to obtain the semianalytical pricing formula for the call options and derive the characteristic functions. We do the calibration to estimate the parameters. The calibration demonstrates that the model provides the best performance among the three models. The numerical result demonstrates that the model has better performance than the double Heston model in fitting with the market implied volatilities for different maturities. The mo

Prompt: Build and evaluate 'Option Pricing under Double Heston Model with Approximative Fractional Stochastic Volatility' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
