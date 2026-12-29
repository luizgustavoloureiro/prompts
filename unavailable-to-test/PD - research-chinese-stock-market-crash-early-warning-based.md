# PD - research-chinese-stock-market-crash-early-warning-based (2022)

Paper: https://doi.org/10.7498/aps.71.20201940

Paper claim (abstract/summary, unproven until replicated): This paper is based on the famous log-periodic power law model (LPPL) in financial physics to warn of the collapse of China's Shanghai Composite Index and GEM Index in June 2015. In view of the existing research using the LPPL model to warn of market crash, only the historical trading data of the market are considered. For the first time, investor sentiment factors are incorporated into the modeling process of LPPL model to improve the early warning effect of LPPL model. Using the text mining technology combined with semantic analysis methods to grasp the financial media's stock evaluation report for word frequency statistics, in order to build the medium sentiment index. The further modified expression of the crash probability function in the LPPL model is represented as a function of historical trading data and medium sentiment, and thus constructing an LPPL-MS combination model to war

Prompt: Build and evaluate 'Research on Chinese stock market crash early warning based on improved log-periodic power law model' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
