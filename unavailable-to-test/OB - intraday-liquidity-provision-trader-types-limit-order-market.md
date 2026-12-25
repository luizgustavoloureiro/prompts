# OB - intraday-liquidity-provision-trader-types-limit-order-market (2012)

Paper: https://doi.org/10.1002/fut.21586

Paper claim (abstract/summary, unproven until replicated): This study examines the dynamic liquidity provision process by institutional and individual traders in the Taiwan index futures market, which is a pure limit order market. The empirical analysis obtains several interesting empirical results. We find that trader type affects liquidity provision in a number of interesting ways. First, although institutional traders use more limit orders than market orders, foreign institution (individual) traders use a relatively higher percentage of market (limit) orders in the early trading session and then switch to more limit (market) orders for the remainder of the day until close to the end of the trading day. Second, net limit order submissions by both institutional and individual traders are positively related to one‐period lagged transitory volatility and negatively related to informational volatility. Third, net limit order submissions by institu

Prompt: Build and evaluate 'Intraday Liquidity Provision by Trader Types in a Limit Order Market: Evidence from Taiwan Index Futures' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
