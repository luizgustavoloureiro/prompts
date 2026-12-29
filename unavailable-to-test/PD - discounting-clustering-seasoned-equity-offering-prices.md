# PD - discounting-clustering-seasoned-equity-offering-prices (2004)

Paper: https://doi.org/10.1017/s0022109000003860

Paper claim (abstract/summary, unproven until replicated): An analysis of 4,814 SEOs during 1986–1999 indicates that the average offering ofnew shares is priced at a discount of 3% from the closing price on the day before the issue. Discounts have risen steadily over time, sharply increasing the indirect costs of issuing seasoned equity. There is evidence of increased clustering of offer prices at integers, and of greater importance in the analyst coverage provided by underwriters. Adjusting for other factors, we find that issues with integer offer prices, and underwriters with highly regarded analysts, are increasingly associated with larger discounts. The rise in discounts is consistent with an increased ability of investment bankers to extract rents from issuing firms.

Prompt: Build and evaluate 'Discounting and Clustering in Seasoned Equity Offering Prices' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
