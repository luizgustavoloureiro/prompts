# PD - treasury-yields-corporate-bond-yield-spreads-empirical-analysis (1996)

Paper: https://doi.org/10.17016/feds.1996.20

Paper claim (abstract/summary, unproven until replicated): This paper empirically examines the relation between the Treasury term structure and spreads of investment grade corporate bond yields over Treasuries. I find that noncallable bond yield spreads fall when the level of the Treasury term structure rises. The extent of this decline depends on the initial credit quality of the bond; the decline is small for Aaa-rated bonds and large for Baa-rated bonds. The role of the business cycle in generating this pattern is explored, as is the link between yield spreads and default risk. I also argue that yield spreads based on commonly-used bond yield indexes are contaminated in two important ways. The first is that they are "refreshed" indexes, which hold credit ratings constant over time; the second is that they usually are constructed with both callable and noncallable bonds. The impact of both of these problems is examined.

Prompt: Build and evaluate 'Treasury Yields and Corporate Bond Yield Spreads: An Empirical Analysis' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
