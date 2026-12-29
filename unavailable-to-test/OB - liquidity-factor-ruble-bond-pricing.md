# OB - liquidity-factor-ruble-bond-pricing (2026)

Paper: https://doi.org/10.31107/2075-1990-2026-2-82-99

Paper claim (abstract/summary, unproven until replicated): Liquidity is the second most significant characteristic of bonds following credit quality. According to trading data from 2017 to 2024 for secondary ruble-denominated local bonds, it has been revealed that in recent years, the overall liquidity of the Russian bond market has significantly increased. However, trading volumes remain at a negligible level compared to the nominal issue volumes. Relative trading volumes significantly decrease in the initial weeks of trading, by 66% in the second week relative to the first week and by 36% in the third week relative to the second week. Then throughout the life of the bonds, these volumes do not recover. Additionally, the impact of the issuer’s creditworthiness on liquidity is taken into consideration. It has been established that the most accurate predictor of the bid-ask spread (BAS) is the number of transactions. In this respect, the riskiest

Prompt: Build and evaluate 'Liquidity Factor in Ruble Bond Pricing' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
