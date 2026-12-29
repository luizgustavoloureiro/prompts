# OB - complexity-behavior-big-small-trading-orders-chinese-stock (2023)

Paper: https://doi.org/10.3390/e25010102

Paper claim (abstract/summary, unproven until replicated): The Chinese stock market exhibits many characteristics that deviate from the efficient market hypothesis and the trading volume contains a great deal of complexity information that the price cannot reflect. Do small or big orders drive trading volume? We studied the complex behavior of different orders from a microstructure perspective. We used ETF data of the CSI300, SSE50, and CSI500 indices and divided transactions into big and small orders. A multifractal detrended fluctuation analysis (MFDFA) method was used to study persistence. It was found that the persistence of small orders was stronger than that of big orders, which was caused by correlation with time. A multiscale composite complexity synchronization (MCCS) method was used to study the synchronization of orders and total volume. It was found that small orders drove selling-out transactions in the CSI300 market and that big or

Prompt: Build and evaluate 'The Complexity Behavior of Big and Small Trading Orders in the Chinese Stock Market' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
