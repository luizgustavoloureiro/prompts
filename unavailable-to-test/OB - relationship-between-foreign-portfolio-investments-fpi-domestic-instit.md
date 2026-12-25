# OB - relationship-between-foreign-portfolio-investments-fpi-domestic-instit (2017)

Paper: https://doi.org/10.26643/gis.v12i6.3306

Paper claim (abstract/summary, unproven until replicated): The present article attempts to understand the relationship between foreign portfolio investment (FPI), domestic institutional investors (DIIs), and stock market returns in India using high frequency data. The study analyses the trading strategies of FPIs, DIIs and its impact on the stock market return. We found that the trading strategies of FIIs and DIIs differ in Indian stock market. While FIIs follow positive feedback trading strategy, DIIs pursue the strategy of negative feedback trading which was more pronounced during the crisis. Further, there is negative relationship between FPI flows and DII flows. The results indicate the importance of developing strong domestic institutional investors to counteract the destabilising nature FIIs, particularly during turbulent times.

Prompt: Build and evaluate 'Relationship between Foreign Portfolio Investments (FPI), Domestic Institutional Investors, and Stock Market Returns in India' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
