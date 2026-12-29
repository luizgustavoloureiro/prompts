# OB - bitcoin-spot-futures-market-microstructure (2020)

Paper: https://doi.org/10.1002/fut.22163

Paper claim (abstract/summary, unproven until replicated): We study Bitcoin (BTC) trading at the Chicago Mercantile Exchange (CME) and four settlement spot exchanges that transact $146 million per day in the BTC/USD pair. Spot market median trade sizes are under $1,300 but exceed $18,000 on the CME. Bid‐ask spreads average 0.0298%. Trade sizes of over $1 million move markets by less than 1%. 2.5% of trades and 15.5% of cancellations on Coinbase take place within 50 ms. Bid‐ask spreads exceed 0.8% for only 226 s. Most executions trade‐through better quotes, with estimated losses of $36 million. The CME leads price discovery. BTC leads Ethereum price adjustment.

Prompt: Build and evaluate 'Bitcoin spot and futures market microstructure' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
