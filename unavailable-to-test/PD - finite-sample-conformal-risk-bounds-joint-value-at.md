# PD - finite-sample-conformal-risk-bounds-joint-value-at (2026)

Paper: https://doi.org/10.3390/math14152847

Paper claim (abstract/summary, unproven until replicated): Financial tail-risk observations are non-exchangeable: serial dependence and regime shifts make their joint law depend on the time ordering, invalidating the exchangeability that standard conformal guarantees assume, and expected shortfall is not elicitable on its own, so a forecaster cannot be calibrated to it as a quantile is to its coverage. We ask whether a black-box value-at-risk and expected-shortfall forecaster can be calibrated under such dependence while retaining finite-sample guarantees. We tune a single inflation parameter by conformal risk control on a bounded monotone loss that couples value-at-risk breach frequency with breach magnitude normalised by the model’s predicted value-at-risk–expected-shortfall gap; the guarantee is thus for a tail-gap-normalised exceedance-severity surrogate, and its expected-shortfall reading depends on the predicted gap being a sound tail-gap 

Prompt: Build and evaluate 'Finite-Sample Conformal Risk Bounds for Joint Value-at-Risk and Expected-Shortfall Forecasting Under Non-Exchangeable Financial Time Series' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
