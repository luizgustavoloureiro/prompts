# PD - influence-implicit-guarantee-yield-spread-chinas-quasi-municipal (2023)

Paper: https://doi.org/10.54097/hbem.v10i.7931

Paper claim (abstract/summary, unproven until replicated): Local government debts are an important part of the bond market. This paper mainly investigates the risk that the implicit guarantee brings to the market of quasi-municipal bonds. The implicit guarantee comes from local government financing vehicles (LGFVs), which are the finance entities for the local government, issue quasi-municipal bonds. Because people are potentially thought these bonds are guaranteed by the local government, the funding cost of quasi-municipal bonds is lower than other bonds. However, some local government's ability to pay back the investors' money is weak which causes some high-rated quasi-municipal bonds to default and triggers many defaults, which, along with the local government's mounting debt, may make investors more concerned about its capacity to repay the loan in the event of default. Therefore, China's central government then issues some policies to redu

Prompt: Build and evaluate 'The Influence of Implicit Guarantee on the Yield Spread of China’s Quasi-municipal Bond' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
