# PD - accounting-stock-options (2005)

Paper: https://doi.org/10.1257/089533005775196714

Paper claim (abstract/summary, unproven until replicated): As public companies begin their new fiscal years, they are implementing a new and controversial Financial Accounting Standards Board (FASB, 2004) proposal for expensing stock options. Applied to 2003 and 2004, this rule would have slashed reported earnings of the Standard & Poor's 500 by 8.6 and 7.4 percent; the effect in the bubble years would have been more than twice as large. We describe the history of how these options have been expensed for financial statement purposes. We assess the new FASB approach and find that it is deeply flawed. The main purpose of the paper is to describe an alternative options expense valuation method, the Bulow-Shoven approach, that addresses these problems. Our approach is simpler than the new FASB methodology, less prone to earnings manipulation and more consistent with the way the rest of compensation is treated in financial statements.

Prompt: Build and evaluate 'Accounting for Stock Options' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
