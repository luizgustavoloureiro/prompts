# PD - what-caused-1987-stock-market-crash-lessons-2008 (2009)

Paper: https://doi.org/10.1108/14757700910959475

Paper claim (abstract/summary, unproven until replicated): Purpose − The purpose of this paper is to review an explanation for the causes of the stock market crash in 1987, update the empirical support for that argument, and compare to recent market developments. Design/methodology/approach − While the market crash on October 19, 1987 was the largest one‐day S&P 500 drop in percentage terms in history (20.47 percent) there was also a large market drop (10.12 percent) in the three trading days before the 1987 crash. Previous research has shown show that the three‐day decline was the largest in more than 40 years, large enough that the drop was news itself (the October 16, 1987 drop immediately before the crash was also an extremely large one‐day decline). The theoretical model of Jacklin et al. show how a surprise significant drop in the market could have provided information to the market that could directly lead to an immediate crash. Findings 

Prompt: Build and evaluate 'What caused the 1987 stock market crash and lessons for the 2008 crash' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
