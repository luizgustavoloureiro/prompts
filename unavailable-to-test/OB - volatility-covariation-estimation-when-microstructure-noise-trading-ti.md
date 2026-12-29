# OB - volatility-covariation-estimation-when-microstructure-noise-trading-ti (2010)

Paper: https://doi.org/10.1111/j.1467-9965.2010.00454.x

Paper claim (abstract/summary, unproven until replicated): This paper considers practically appealing procedures for estimating intraday volatility measures of financial assets. The underlying microstructure model accommodates the inherent properties of ultra high‐frequency data with the assumption of continuous efficient price processes. In this model, microstructure noise and trading times are endogenous but do not only depend on the prices. Using the (observed) last traded prices of the assets, we develop a new approach that enables to approximate the values of the efficient prices at some random times. Based on these approximated values, we build an estimator of the integrated volatility and give its asymptotic theory. We also give a consistent estimator of the integrated covariation when two assets (asynchronous by construction of the model) are observed.

Prompt: Build and evaluate 'VOLATILITY AND COVARIATION ESTIMATION WHEN MICROSTRUCTURE NOISE AND TRADING TIMES ARE ENDOGENOUS' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
