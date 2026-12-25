# PD - semi-strong-form-market-efficiency-stock-markets-low (2017)

Paper: https://doi.org/10.1177/0972150917721768

Paper claim (abstract/summary, unproven until replicated): This study uses the event study methodology to explore semi-strong form market efficiency in the context of low levels of trading activity. Covering six frontier stock markets, it investigates stock price reaction to major national news events that include natural disasters, parliamentary elections and credit rating reviews and the international events such as international terrorist incidents, major events surrounding the 2007/2008 sub-prime mortgage crisis and the United Kingdom’s referendum on membership in the European Union (Brexit). The results of the event studies, which feature a correction for low levels of trading activity, show that in sharp contrast with more actively traded markets, stock prices on markets with relatively low levels of trading activity did not react to the vast majority of major news events, and only tended to react to rare events with major consequences. Us

Prompt: Build and evaluate 'Semi-strong Form Market Efficiency in Stock Markets with Low Levels of Trading Activity: Evidence from Stock Price Reaction to Major National and International Events' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
