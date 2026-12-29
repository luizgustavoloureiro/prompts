# OB - do-proprietary-algorithmic-traders-withdraw-liquidity-during-market (2018)

Paper: https://doi.org/10.1111/fima.12238

Paper claim (abstract/summary, unproven until replicated): We investigate the role of proprietary algorithmic traders in facilitating liquidity in a limit order market. Using order‐level data from the National Stock Exchange of India, we find that proprietary algorithmic traders increase limit order supply following periods of both high short‐term stock‐specific volatility and extreme stock price movement. Even following periods of high marketwide volatility, they do not decrease their supply of liquidity. We define orders from high‐frequency traders as a subclass of orders from proprietary algorithmic traders that are revised in less than three milliseconds. The behavior of high‐frequency trading mimics the behavior of its parent class. This is inconsistent with the theory that fast traders leave the market when stress situations arise, although their limit‐order‐supplying behavior becomes weaker when the increase in short‐term volatility is mo

Prompt: Build and evaluate 'Do Proprietary Algorithmic Traders Withdraw Liquidity during Market Stress?' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
