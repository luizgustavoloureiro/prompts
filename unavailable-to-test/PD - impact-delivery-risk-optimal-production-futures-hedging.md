# PD - impact-delivery-risk-optimal-production-futures-hedging (2003)

Paper: https://doi.org/10.1023/b:eufi.0000022146.03901.60

Paper claim (abstract/summary, unproven until replicated): Multiple delivery specifications exist on nearly all commodity futures contracts. Sellers are typically allowed to choose among several grades of the underlying commodity. On the delivery day, the futures price converges to the spot price of the cheapest-to-deliver grade rather than to that of the par-delivery grade of the commodity, thereby imposing an additional delivery risk on hedgers. This paper derives the optimal production and futures hedging strategy for a risk-averse competitive firm facing delivery risk. We show that the option value of the multiple delivery specification induces the firm to produce more with than without the delivery risk if the firm gauges this value higher than the market. We further show that if the delivery risk is additively related to the commodity price risk, the firm optimally under-hedges its risk exposure. On the other hand, if the delivery risk is 

Prompt: Build and evaluate 'The Impact of Delivery Risk on Optimal Production and Futures Hedging' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
