# PD - credit-risk-components-swap-portfolio (2003)

Paper: https://doi.org/10.1002/fut.10113

Paper claim (abstract/summary, unproven until replicated): Thanks to the recent development of analytical pricing models for swaps with bilateral credit risk, a comprehensive analysis of the dimensions of default risk has become possible. Using the model developed by Hübner ( 2001 ) for IRS and CS, this article investigates the impact of structural and temporary credit risk changes on swap prices. It emphasizes that large variations in swap values and sensitivities may exist depending on the sources of credit risk differences between the counterparties. This phenomenon is stronger for CS because of the exchange of principal and an additional correlation risk that exhibits a nonnegligible impact on the contract value. The influence of a netting master agreement also can be analyzed for a wide range of initial contract values and netted notionals. The results confirm the hedging properties put forward by Duffie and Huang ( 1996 ) as a special case

Prompt: Build and evaluate 'The credit risk components of a swap portfolio' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
