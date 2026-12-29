# PD - credit-derivatives-pricing-stochastic-volatility-models (2013)

Paper: https://doi.org/10.1142/s0219024913500192

Paper claim (abstract/summary, unproven until replicated): This paper proposes a model for pricing credit derivatives in a defaultable HJM framework. The model features hump-shaped, level dependent, and unspanned stochastic volatility, and accommodates a correlation structure between the stochastic volatility, the default-free interest rates, and the credit spreads. The model is finite-dimensional, and leads (a) to exponentially affine default-free and defaultable bond prices, and (b) to an approximation for pricing credit default swaps and swaptions in terms of defaultable bond prices with varying maturities. A numerical study demonstrates that the model captures stylized various features of credit default swaps and swaptions.

Prompt: Build and evaluate 'CREDIT DERIVATIVES PRICING WITH STOCHASTIC VOLATILITY MODELS' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
