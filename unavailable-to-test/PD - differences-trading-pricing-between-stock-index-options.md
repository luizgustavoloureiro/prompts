# PD - differences-trading-pricing-between-stock-index-options (2014)

Paper: https://doi.org/10.1287/mnsc.2013.1841

Paper claim (abstract/summary, unproven until replicated): We find that the demand for stock options that increases exposure to the underlying is positively related to the individual investor sentiments and past market returns, whereas the demand for index options is invariant to these factors. These differences in trading patterns are also reflected in the differences in the composition of traders with different types of options—options on stocks are actively traded by individual investors, whereas trades in index options are more often motivated by the hedging demand of sophisticated investors. Consistent with a demand-based view of option pricing, the individual investor sentiments and past market returns are related to time-series variations in the slope of the implied volatility smile of stock options, but they have little impact on the prices of index options. The pricing impact is more pronounced in options with a higher concentration of 

Prompt: Build and evaluate 'Differences in Trading and Pricing Between Stock and Index Options' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
