# OB - do-foreign-funds-affect-indonesian-capital-market-liquidity (2021)

Paper: https://doi.org/10.31849/jieb.v18i2.6313

Paper claim (abstract/summary, unproven until replicated): Trading Volume (Liquidity) is the perfect complement to returns. Therefore, research regarding volume becomes an important thing in the capital market. Various factors that influence the Liquidity (TV) are bid-ask spread; interest rates, exchange rates, and foreign funds. The study uses Amihud Illiquidity Ratio (AIR) as a proxy for liquidity. The data is the Indonesian Composite Index for liquidity, and all variables, daily basis; 2016-2019 period, divided into odd and even semester, with the linear regression model. The results showed that the bid-ask spread decreases trading volume, exchange rate and interest rates had a positive effect on AIR, where the greater the depreciation and the higher the interest rates, the lower the liquidity. For 2019, the foreign fund has a negative coefficient, which shows foreign funds increase capital market liquidity. In 2019, there will be a strengthe

Prompt: Build and evaluate 'DO FOREIGN FUNDS AFFECT INDONESIAN CAPITAL MARKET LIQUIDITY?' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
