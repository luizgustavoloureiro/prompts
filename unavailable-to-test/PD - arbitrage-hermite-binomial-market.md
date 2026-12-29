# PD - arbitrage-hermite-binomial-market (2022)

Paper: https://doi.org/10.3390/fractalfract6120702

Paper claim (abstract/summary, unproven until replicated): Much attention has been paid to the arbitrage opportunities in the Black–Scholes model when it is driven by fractional Brownian motions. It is natural to ask whether there exists arbitrage or not when we focus on other fractional processes, such as the Hermite process. We set forth an approximation of the Hermite Black–Scholes model by random walks in the Skorokhod topology, and apply the Donsker type approximation to the Hermite process as the Hurst index is greater than 12. We find that the binary model approximation of the Black–Scholes model driven by Hermite processes also admits arbitrage opportunities. Several numerical examples of the Hermite binomial model are presented as demonstration. Moreover, we provide an option pricing model when the geometric Hermite processes drives the price fluctuations of the underlying asset.

Prompt: Build and evaluate 'Arbitrage in the Hermite Binomial Market' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
