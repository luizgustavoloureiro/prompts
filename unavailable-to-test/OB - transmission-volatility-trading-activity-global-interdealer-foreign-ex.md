# OB - transmission-volatility-trading-activity-global-interdealer-foreign-ex (2006)

Paper: https://doi.org/10.17016/ifdp.2006.863

Paper claim (abstract/summary, unproven until replicated): This paper studies the transmission of volatility and trading activity in the foreign exchange market across trading regions for the euro-dollar and dollar-yen currency pairs, using high-frequency intraday data from Electronic Broking Services (EBS). In contrast with previous studies that use indicative quote frequency to proxy for trading activity, we use actual regional trading volume to identify five distinct trading regions in the foreign exchange market: Asia Pacific, the Asia-Europe overlap, Europe, the Europe-America overlap, and America. Based on realized volatility computed from high-frequency data and a regional volatility model, we find statistically significant evidence for volatility spillovers at both the own-region and the inter-region levels, but the economic significance of own-region spillovers is much more important than that of inter-region spillovers. We also examine

Prompt: Build and evaluate 'Transmission of Volatility and Trading Activity in the Global Interdealer Foreign Exchange Market: Evidence from Electronic Broking Services (EBS) Data' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
