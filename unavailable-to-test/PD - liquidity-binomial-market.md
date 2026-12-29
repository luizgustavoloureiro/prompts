# PD - liquidity-binomial-market (2010)

Paper: https://doi.org/10.1111/j.1467-9965.2010.00462.x

Paper claim (abstract/summary, unproven until replicated): We study the binomial version of the illiquid market model introduced by Çetin, Jarrow, and Protter for continuous time and develop efficient numerical methods for its analysis. In particular, we characterize the liquidity premium that results from the model. In Çetin, Jarrow, and Protter, the arbitrage free price of a European option traded in this illiquid market is equal to the classical value. However, the corresponding hedge does not exist and the price is obtained only in L 2 ‐approximating sense. Çetin, Soner, and Touzi investigated the super‐replication problem using the same supply curve model but under some restrictions on the trading strategies. They showed that the super‐replicating cost differs from the Black–Scholes value of the claim, thus proving the existence of liquidity premium. In this paper, we study the super‐replication problem in discrete time but with no assumpti

Prompt: Build and evaluate 'LIQUIDITY IN A BINOMIAL MARKET' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
