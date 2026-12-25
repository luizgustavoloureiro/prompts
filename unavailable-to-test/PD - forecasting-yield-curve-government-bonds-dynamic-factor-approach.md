# PD - forecasting-yield-curve-government-bonds-dynamic-factor-approach (2017)

Paper: https://doi.org/10.1108/mf-11-2016-0330

Paper claim (abstract/summary, unproven until replicated): Purpose Forecasting the future movement of yield curves contains valuable information for both academic and practical issues such as bonding pricing, portfolio management, and government policies. The purpose of this paper is to develop a dynamic factor approach that can provide more precise and consistent forecasting results under various yield curve dynamics. Design/methodology/approach The paper develops a unified dynamic factor model based on Diebold and Li (2006) and Nelson and Siegel (1987) three-factor model to forecast the future movement yield curves. The authors apply the state-space model and the Kalman filter to estimate parameters and extract factors from the US yield curve data. Findings The authors compare both in-sample and out-of-sample performance of the dynamic approach with various existing models in the literature, and find that the dynamic factor model produces the 

Prompt: Build and evaluate 'Forecasting the yield curve of government bonds: a dynamic factor approach' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
