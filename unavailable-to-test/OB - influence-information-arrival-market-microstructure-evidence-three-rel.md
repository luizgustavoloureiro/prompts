# OB - influence-information-arrival-market-microstructure-evidence-three-rel (1999)

Paper: https://doi.org/10.1111/j.1540-6288.1999.tb00442.x

Paper claim (abstract/summary, unproven until replicated): This study examines the influence of information arrival on market microstructure for the MMI, NYSE, and S&P 500 stock index futures markets, with special emphasis on the effects of opening and closing of trading and expiration of contracts on price movements and trading activities. The results of the examination show that although the opening of the (MMI) futures market is associated with higher volatility, it is when the spot market opens that volatility reaches its highest level. Similarly, the closing of the futures markets, though more volatile, is not as volatile as the closing of the spot markets. Trading patterns, on the other hand, are distinct from volatility. For MMI, trading declines consistently after the close of the spot market. In contrast, the NYSE and S&P 500 continue to trade and reach a peak at the close of the futures markets. Expiration effects are evidenced by the 

Prompt: Build and evaluate 'The Influence of Information Arrival on Market Microstructure: Evidence from Three Related Markets' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
