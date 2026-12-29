# OB - statistical-characteristics-price-impact-high-frequency-trading (2020)

Paper: https://doi.org/10.1515/snde-2018-0067

Paper claim (abstract/summary, unproven until replicated): Trading volume changes based on market microstructure will impact asset prices, which will lead to transaction price changes. Based on the extended Hasbrouck–Foster–Viswanathan (HFV) model, we study the statistical characteristics of daily permanent price impact and daily temporary price impact using high-frequency data from Chinese Stock Markets. We estimate this model using tick-by-tick data for 16 selected stocks that are traded on the Shanghai Stock Exchange. We find the following: (1) the time series of both the permanent price impact and temporary price impact exist in stationarity and long-term memory; (2) there is a strong correlation between the permanent price impact among assets, while the correlation coefficient of the temporary price impact is generally weak; (3) the time interval has no significant influence on the trade volume and the price change at the tick frequency, wh

Prompt: Build and evaluate 'Statistical characteristics of price impact in high-frequency trading' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
