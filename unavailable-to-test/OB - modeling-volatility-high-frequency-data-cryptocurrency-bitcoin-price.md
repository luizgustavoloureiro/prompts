# OB - modeling-volatility-high-frequency-data-cryptocurrency-bitcoin-price (2022)

Paper: https://doi.org/10.22161/ijaers.99.62

Paper claim (abstract/summary, unproven until replicated): The cryptocurrency namely Bitcoin is a decentralized cryptocurrency considered a type of digital asset that uses public-key cryptography to record, sign and send transactions over the Bitcoin blockchain. All transaction processes are performed without the oversight of a central authority. The time series data for Bitcoin price movement exhibit time-varying volatility and volatility clustering. This study aims to evaluate the time-varying volatility of Bitcoin price using the Generalized Autoregressive Conditional Heteroskedasticity (GARCH) model. This study uses daily share prices starting from July 2017 until July 2022. The mean equation was developed using the ARMA (1,1) for Bitcoin return. Next, this study evaluated OLS, GARCH, GARCH-M, and E-GARCH models. The result shows the EGARCH (1,1) model exhibits its lowest error of AIC with a value of 5.5984. The autocorrelation test was perf

Prompt: Build and evaluate 'Modeling Volatility for High-Frequency Data of Cryptocurrency Bitcoin Price using Generalized Autoregressive Conditional Heteroskedasticity (GARCH) Model' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
