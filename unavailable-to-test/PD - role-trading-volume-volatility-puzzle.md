# PD - role-trading-volume-volatility-puzzle (2015)

Paper: https://doi.org/10.1111/ajfs.12113

Paper claim (abstract/summary, unproven until replicated): We find that the negative average‐return differential between high‐ and low‐volatility stocks—the so‐called “volatility puzzle”—is particularly more pronounced when both groups of stocks have large trading volume. Conversely, the return differential is completely absent among low‐turnover stocks. Such a high turnover‐conditional volatility‐future return relation is long‐lived and present in various segments of the market and in different time‐periods—e.g., in both small and large stocks and during low‐ as well as high‐investor sentiment periods. While the information contents of large trading volume are likely to be multi‐dimensional—thereby allowing for different explanations, our results at least suggest that trading volume is a useful empirical guide to where to (not) find the average return differential between low‐ and high‐volatility stocks. We also illustrate, in a setting that is

Prompt: Build and evaluate 'The Role of Trading Volume in the “Volatility Puzzle”' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
