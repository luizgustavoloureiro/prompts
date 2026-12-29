# OB - size-effect-market-wide-liquidity-commonality-evidence-indian (2019)

Paper: https://doi.org/10.15388/omee.2019.10.17

Paper claim (abstract/summary, unproven until replicated): Liquidity commonality and the co-movements in trading costs related to such commonality have remarkable implications in market microstructure. Analyzing and identifying such commonality will enable the investor and policy maker to discover evidence regarding the inventory risks and asymmetric information in uencing individual securities’ liquidity. Thus, this study aims at documenting the liquidity commonality and measuring its extent in the Indian stock market. Employing fourteen liquidity measures a ributed to the cost, quantity, time, and multidimensional aspects of liquidity, it empirically proves the existence of co-movements among market-wide liquidity and the individual securities’ liquidity. The study also shows the presence of a size effect in liquidity commonality in Indian stock market. It is found that the slope coefficient indicating the interface between market-wide liquidi

Prompt: Build and evaluate 'Size Effect in Market-wide Liquidity Commonality: Evidence from the Indian Stock Market' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
