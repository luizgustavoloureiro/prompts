# OB - changing-size-futures-contract-liquidity-microstructure-effects (1999)

Paper: https://doi.org/10.1111/j.1540-6288.1999.tb00470.x

Paper claim (abstract/summary, unproven until replicated): We analyze the relation between contract size and liquidity using data from the respecification of Sydney Future Exchange's (SFE) Share Price Index (SPI) and 90‐day Bank Accepted Bill (BAB) futures contracts. Respecification of SPI and BAB contracts presents a unique opportunity to investigate the effects of a change in futures contract size. SFE decreased the size of SPI futures by a factor of four while increasing its minimum tick. The BAB contract was doubled in size with the minimum tick size left unchanged. We find, after controlling for market factors, that the respecification of the SPI futures resulted in higher trading volume, while that of BAB futures decreased trading volume. The results regarding spreads are ambiguous. Based on two cases investigated, we conclude that decreasing the futures contract size was effective in terms of enhancing liquidity while increasing the size 

Prompt: Build and evaluate 'Changing the Size of a Futures Contract: Liquidity and Microstructure Effects' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
