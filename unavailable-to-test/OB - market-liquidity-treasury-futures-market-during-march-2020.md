# OB - market-liquidity-treasury-futures-market-during-march-2020 (2025)

Paper: https://doi.org/10.17016/feds.2025.038

Paper claim (abstract/summary, unproven until replicated): We study the behavior of liquidity providers and liquidity consumers in the 10-year U.S. Treasury futures market during the height of the COVID-19 shock in March 2020, a period of market turmoil when demand for liquidity was high. In March 2020, PTFs reduced their volume of liquidity providing trades as a share of total trading volume. However, they still accounted for the lion share of total liquidity provision and their liquidity provision improved market liquidity. In contrast, dealers (banks and non-banks) increased their volume of liquidity providing trades as a share of total trading volume, but their activity did not have a large effect on overall liquidity. Among the traders that place liquidity consuming trades, asset managers had the largest impact on liquidity by increasing transaction costs. Despite a significant attention to the role of basis traders in the Treasury market d

Prompt: Build and evaluate 'Market Liquidity in Treasury Futures Market During March 2020' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
