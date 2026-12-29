# PD - yield-curve-s-amp-p-returns (2024)

Paper: https://doi.org/10.47954/ijcbe.5.1.3

Paper claim (abstract/summary, unproven until replicated): The objective of this paper was to explore the predictive power of the US Treasury yield curve spread for subsequent short- to medium term S&amp;P 500 returns (holding periods of 1-36 months), over the past 35 years. Stock returns were lowest (and even negative) when the yield curve inverted, especially if the spread was increasing - a situation that usually coincided with monetary policy changing from restrictive to expansionary (the so-called “Fed pivot”). On the other hand, a positive yield curve was typically followed by positive stock returns in mostly all examined holding periods. The highest average returns were recorded when the yield curve was normal and the spread decreasing – i.e., when the economic and stock market recovery was well underway and when the steep yield curve gradually started to flatten and normalize. Regression analysis indicated that, in the short-term, yield 

Prompt: Build and evaluate 'Yield Curve and S&amp;P Returns' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
