# PD - evolving-american-investing-attitudes-hybrid-shift-mutual-fund (2012)

Paper: https://doi.org/10.19030/jber.v10i11.7360

Paper claim (abstract/summary, unproven until replicated): This paper studies the dramatic evolution in the way American investors choose to invest in the mutual fund industry. The industrys change from direct-to-shareholder model to a third-party distribution model is discussed, as well as the implications for future mutual fund investors. Ever since the first recorded asset and debt managers arose in the 14th and 15th centuries in Europe, investing has grown into a tug-and-pull type of system that the human mind seems drawn to. The way that Americans choose to invest their money is changing as we enter the 21st century and the new methods and procedures are having a greater impact than many of us realize. In the U.S., trillions of dollars each year are invested in mutual funds, but more and more investors are taking a less-involved route by allowing financial analysts to choose where their money is invested. In the following pages, we will tak

Prompt: Build and evaluate 'Evolving American Investing Attitudes: The Hybrid Shift In Mutual Fund Distribution' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
