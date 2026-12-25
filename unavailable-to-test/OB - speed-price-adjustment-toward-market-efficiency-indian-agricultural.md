# OB - speed-price-adjustment-toward-market-efficiency-indian-agricultural (2023)

Paper: https://doi.org/10.1108/jadee-01-2023-0017

Paper claim (abstract/summary, unproven until replicated): Purpose This study examines the semi-strong market efficiency of the Indian agricultural commodity market in light of market reforms and policies. This study investigates whether the market reforms have boosted the speed of price adjustment and influenced the market quality. Design/methodology/approach The study used the daily data of nine agricultural commodities. To precisely capture the effects of market microstructure changes, this study split the whole data into pre- and post-ban and pre- and post-reform eras. To ascertain the velocity of price adjustment, the authors used the ARMA (1,1) model, and the ADD VRatio was employed to identify the price movement on a specific day. Findings This study found that full incorporation of information happens sometimes. The authors noticed no gradual progress in the quickness of price adjustment. Since both methods suggested the same result for 

Prompt: Build and evaluate 'Speed of price adjustment toward market efficiency of Indian agricultural commodity market: a market microstructure analysis of market quality' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
