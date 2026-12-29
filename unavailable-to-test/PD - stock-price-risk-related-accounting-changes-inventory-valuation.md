# PD - stock-price-risk-related-accounting-changes-inventory-valuation (1975)

Paper: https://doi.org/10.2308/tar-4506016

Paper claim (abstract/summary, unproven until replicated): During an inflationary period, changes to the last in, first out (LIFO) method of inventory valuation generally result in reduction of reported earnings and in deferment of tax payments. If the investors rely on the reported earnings, the stock price of the firms which change to the LIFO method will decrease and if they rely on the economic value of the firms, the stock price will increase. Several studies of the relationship between accounting changes and stock price behavior have been conducted by using a research design, as of April 1975. The design involves the use of the market model to isolate the stock price changes associated with specific events from the market-wide price changes. The article attempts to measure the association between the accounting and price changes by abstracting the effect of risk changes. This is accomplished by estimating the time path of the relative risk

Prompt: Build and evaluate 'Stock Price and Risk Related to Accounting Changes in Inventory Valuation.' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
