# PD - inverted-yield-curve-performance-stocks-different-market-capitalizatio (2011)

Paper: https://doi.org/10.1177/097324701100700301

Paper claim (abstract/summary, unproven until replicated): This paper investigates in the context of the Indian markets the linkage between the effects of an inverted yield curve and the performance of stocks of different market capitalizations i.e. the small, big and mid-cap stocks for the period 2007–09. An attempt was made to find out if there is any particular stock group that performed significantly well during the period of inverted yield curve and more specifically if there is a ‘Big Firm Effect’ associated with the Yield Curve Inversion wherein the Big-cap stocks outperform the mid and the small stocks in the post inversion period. The study indicates that in the case of Indian markets there is no Big firm Effect associated with the inverted yield-curve phenomenon which is unlike the results of the studies based on the US market. Thus the investors in the Indian market should be careful while taking any investment decision based on the i

Prompt: Build and evaluate 'Inverted Yield Curve and Performance of Stocks of Different Market Capitalizations' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
