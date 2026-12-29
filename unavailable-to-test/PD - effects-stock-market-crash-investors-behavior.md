# PD - effects-stock-market-crash-investors-behavior (2015)

Paper: https://doi.org/10.31580/jmi.v6i1.42

Paper claim (abstract/summary, unproven until replicated): Stock exchanges crises have remained the major dilemma for countries from many years. This study was conducted to identify the various factors of the effects of stock market crash on investorsâ€™ behavior. The crash occurred in March 2005. The data collected was a five-year w.e.f. 2005, which is the primary data and was collected in Peshawar from brokerage houses. The objective of the study was to investigate the perceptions of investors about the main causes of the crash, to observe the relationship between money losses and the shares invested in high and low rated companies. Chi square test was applied to check the difference between before and after crash investment and association among investment in high and low rated companies. During test result itâ€™s been vivid that my alternate hypothesis that is H1 showed significant result reflecting that sentiment are highly influenced by th

Prompt: Build and evaluate 'Effects of Stock Market Crash on Investors Behavior' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
