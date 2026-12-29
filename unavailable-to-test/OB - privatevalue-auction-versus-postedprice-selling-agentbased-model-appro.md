# OB - privatevalue-auction-versus-postedprice-selling-agentbased-model-appro (2015)

Paper: https://doi.org/10.1002/isaf.1381

Paper claim (abstract/summary, unproven until replicated): Summary An agent‐based first‐price private‐value auction and an agent‐based posted‐price market are developed to compare these selling methods when buyers have private values. If the seller cannot impose a reserve price and has little uncertainty about the item's value, the seller's expected revenue is highest in the posted‐price market. Otherwise, the seller is better off selling the item with the auction. Using a genetic algorithm and Monte Carlo integration solved the agent‐based models quicker and provided more precise answers than solving models with particle swarm optimization and using the trapezoidal rule for numerical integration. Copyright © 2015 John Wiley & Sons, Ltd.

Prompt: Build and evaluate 'Private‐Value Auction Versus Posted‐Price Selling: An Agent‐Based Model Approach' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
