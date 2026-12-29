# PD - impact-passive-investing-corporate-valuations (2012)

Paper: https://doi.org/10.1108/03074351211266793

Paper claim (abstract/summary, unproven until replicated): Purpose The purpose of this paper is to explore the impact of S&P 500 index fund money flow on the valuations of companies that are constituents of the index and those that are not. Design/methodology/approach To examine the impact of passive investing on corporate valuations, the authors run panel regressions of price‐to‐earnings ratio on aggregate money flow into S&P 500 index funds and control for various accounting variables that impact price‐to‐earnings ratio. These regressions involve two samples of stocks. The first sample consists of S&P 500 constituents. The second consists of large‐cap stocks that are not constituents of the S&P 500. The authors also run a set of separate regressions with price‐to‐book ratio rather than price‐to‐earnings ratio as the dependent variable. Findings It is found that the valuations of S&P 500 constituents increased by 139 to 167 basis points relativ

Prompt: Build and evaluate 'The impact of passive investing on corporate valuations' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
