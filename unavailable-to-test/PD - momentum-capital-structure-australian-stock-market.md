# PD - momentum-capital-structure-australian-stock-market (2025)

Paper: https://doi.org/10.1002/jcaf.22806

Paper claim (abstract/summary, unproven until replicated): Although there is broad consensus on a robust momentum effect in Australia, the interaction between momentum and capital structure has been underexplored in the literature. This paper explicitly examines whether capital structure promotes momentum trading in the Australian stock market. The data sample includes over 1800 stocks listed on the Australian Stock Exchange from 2000 to 2023. We construct momentum portfolios using the monthly rolling and overlapping techniques. Two ratios are calculated to measure the firms’ capital structure: the book‐value and market‐value financial leverages. Irrespective of the capital structure measure, the superior returns of the Winner quintile are concentrated in highly leveraged stocks. In contrast, the high‐leverage Loser performs worst among the Loser quintile. The return of momentum strategy enhanced with capital structure is more than 1.5 times the

Prompt: Build and evaluate 'Momentum and Capital Structure in the Australian Stock Market' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
