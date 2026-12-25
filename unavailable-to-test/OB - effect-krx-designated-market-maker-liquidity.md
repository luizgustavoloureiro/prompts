# OB - effect-krx-designated-market-maker-liquidity (2022)

Paper: https://doi.org/10.26845/kjfs.2022.02.51.1.027

Paper claim (abstract/summary, unproven until replicated): The transformation of order-driven markets into a hybrid market by introducing market makers reflects the global trend to increase market quality factors, such as liquidity. This study evaluates how market makers influence liquidity, using the data on market maker-designated stocks collected in 2020. The analysis of the effectiveness of the market maker and significance of individual stock-level liquidity shows that the effect of newly designated stocks is higher than that of undesignated stocks. The study finds that the effect of increasing the stock liquidity of consecutively designated market makers is lower than that of the newly designated market makers; in particular, the effect of increased liquidity dominated the effect of the entire sample period during which short selling was banned. These empirical findings are interpreted as the effect of funds inflow, which occurred due to t

Prompt: Build and evaluate 'Effect of KRX Designated Market Maker on Liquidity' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
