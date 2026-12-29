# OB - simulation-model-stock-exchange-trading (1983)

Paper: https://doi.org/10.1177/003754978304100502

Paper claim (abstract/summary, unproven until replicated): A simulation model of stock exchange trading is used to test the impact of various stabilization policies on a stock's market per formance characteristics (price volatility, the size of its bid-ask spread, and autocorrelation patterns in the security's returns). Market participants include large and small traders, a pure stabilizer, and a speculating stabilizer. The "market architecture" includes the arrival of market and limit orders the maintenance of a limit order book, and the handling of trade execution. Each type of stabilizer improves the operating characteristics of the market, with the speculating stabilizer having a bigger impact and realizing more profits than the pure stabilizer. Using the mechanism of simulation to eliminate other sources of the stabilizer's profit, we find that stabilization per se is an un profitable activity. We then suggest additional ways in which the s

Prompt: Build and evaluate 'A simulation model of stock exchange trading' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
