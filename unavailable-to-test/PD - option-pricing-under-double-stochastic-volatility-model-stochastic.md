# PD - option-pricing-under-double-stochastic-volatility-model-stochastic (2020)

Paper: https://doi.org/10.1155/2020/2743676

Paper claim (abstract/summary, unproven until replicated): We present option pricing under the double stochastic volatility model with stochastic interest rates and double exponential jumps with stochastic intensity in this article. We make two contributions based on the existing literature. First, we add double stochastic volatility to the option pricing model combining stochastic interest rates and jumps with stochastic intensity, and we are the first to fill this gap. Second, the stochastic interest rate process is presented in the Hull–White model. Some authors have concentrated on hybrid models based on various asset classes in recent years. Therefore, we build a multifactor model with the term structure of stochastic interest rates. We also approximated the pricing formula for European call options by applying the COS method and fast Fourier transform (FFT). Numerical results display that FFT and the COS method are much faster than the num

Prompt: Build and evaluate 'Option Pricing under Double Stochastic Volatility Model with Stochastic Interest Rates and Double Exponential Jumps with Stochastic Intensity' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
