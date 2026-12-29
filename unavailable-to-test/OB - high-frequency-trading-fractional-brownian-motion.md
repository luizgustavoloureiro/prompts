# OB - high-frequency-trading-fractional-brownian-motion (2020)

Paper: https://doi.org/10.1007/s00780-020-00439-y

Paper claim (abstract/summary, unproven until replicated): In the high-frequency limit, conditionally expected increments of fractional Brownian motion converge to a white noise, shedding their dependence on the path history and the forecasting horizon and making dynamic optimisation problems tractable. We find an explicit formula for locally mean–variance optimal strategies and their performance for an asset price that follows fractional Brownian motion. Without trading costs, risk-adjusted profits are linear in the trading horizon and rise asymmetrically as the Hurst exponent departs from Brownian motion, remaining finite as the exponent reaches zero while diverging as it approaches one. Trading costs penalise numerous portfolio updates from short-lived signals, leading to a finite trading frequency, which can be chosen so that the effect of trading costs is arbitrarily small, depending on the required speed of convergence to the high-frequenc

Prompt: Build and evaluate 'High-frequency trading with fractional Brownian motion' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
