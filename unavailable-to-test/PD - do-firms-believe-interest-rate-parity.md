# PD - do-firms-believe-interest-rate-parity (2010)

Paper: https://doi.org/10.1093/rof/rfq001

Paper claim (abstract/summary, unproven until replicated): Using a broad sample of international corporate bond offerings, we provide evidence that corporate borrowers make opportunistic currency choices, in that they denominate the currency of their bonds in a manner that is inconsistent with a belief in either covered or uncovered interest rate parity. Using firm-level tests, we identify a number of characteristics of firms that engage in opportunistic behavior. We observe that large issuers located in developed markets with investment-grade ratings and low cash flow characterize those firms that are responsive to covered borrowing rate differences across currencies. Corporate responsiveness to uncovered borrowing rate differences appears more general. We observe that although the gains firms achieve through opportunistic currency denomination are economically significant, the yield differential tends to systematically decline after issuance. 

Prompt: Build and evaluate 'Do Firms Believe in Interest Rate Parity?' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
