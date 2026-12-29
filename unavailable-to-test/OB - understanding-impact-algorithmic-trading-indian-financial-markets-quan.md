# OB - understanding-impact-algorithmic-trading-indian-financial-markets-quan (2025)

Paper: https://doi.org/10.9734/ajarr/2025/v19i2891

Paper claim (abstract/summary, unproven until replicated): This paper explores the transformative impact of algorithmic trading on the Indian financial markets, with a focus on market volatility, liquidity, and efficiency. The aim of the paper is to examine the impact of Algorithmic trading on Indian financial market and to assess the role of high-frequency trading in market liquidity and efficiency. In study design, used a mixed-methods approach, the study combines quantitative analysis of historical trading data from the Bombay Stock Exchange (BSE) and National Stock Exchange (NSE) with qualitative insights from regulatory filings and industry reports. The study employed the time series analysis, event studies and regression analysis techniques for analyzed the Market volatility (standard deviation of returns), liquidity (bid-ask spread), and trading volumes. The findings highlight significant benefits, including enhanced liquidity, tighter sp

Prompt: Build and evaluate 'Understanding the Impact of Algorithmic Trading on Indian Financial Markets: A Quantitative Analysis' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
