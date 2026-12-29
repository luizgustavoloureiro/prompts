# OB - optimal-execution-cost-liquidation-through-limit-order-market (2016)

Paper: https://doi.org/10.1142/s0219024916500047

Paper claim (abstract/summary, unproven until replicated): We study the problem of optimally liquidating a large portfolio position in a limit-order market. We allow for both limit and market orders and the optimal solution is a combination of both types of orders. Market orders deplete the order book, making future trades more expensive, whereas limit orders can be entered at more favorable prices but are not guaranteed to be filled. We model the bid-ask spread with resilience by a jump process, and the market-order arrival process as a controlled Poisson process. The objective is to minimize the execution cost of the strategy. We formulate the problem as a mixed stochastic continuous control and impulse problem for which the value function is shown to be the unique viscosity solution of the associated variational inequalities. We conclude with a calibration of the model on recent market data and a numerical implementation.

Prompt: Build and evaluate 'OPTIMAL EXECUTION COST FOR LIQUIDATION THROUGH A LIMIT ORDER MARKET' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
