# PD - lead-lag-relationship-between-volatility-index-stock-market (2005)

Paper: https://doi.org/10.1108/jdqs-02-2005-b0004

Paper claim (abstract/summary, unproven until replicated): This study examines the lead-lag relationship between KOSPI200 and the volatility index based on the implied volatility from the KOSPI200 options. The sample period covers from January 2, 2003 to June 30, 2004. Both daily and minute-by-minute data were used for the lead-lag analysis. The study also determines whether the response of volatil ity index to KOSPI200 is symmetric or not. The most important findings may be summarized as follows. First, there is no lead-lag relationship between the change in volatility index and the KOSPI200 returns on a daily basis. However, on a minute-by-minute basis, volatility index leads KOSPI200 for the group of largest increases in volatility index, and the opposite is true for the group of largest decreases and least changes in volatility index. The option market appears to react more quickly to volatility increases, while the stock market seems more s

Prompt: Build and evaluate 'Lead-Lag Relationship between Volatility Index and Stock Market Index' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
