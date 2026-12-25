# PD - revisiting-famafrenchs-asset-pricing-model-mcb-volatility-risk (2020)

Paper: https://doi.org/10.1108/jrf-07-2019-0130

Paper claim (abstract/summary, unproven until replicated): Purpose Since the introduction of VIX to measure the spot volatility in the stock market, VIX and its futures have been widely considered to be the standard of underlying investor sentiment. This study aims to examine how the magnitude of contango or backwardation (MCB volatility risk factor) derived from VIX and VIX3M may affect the pricing of assets. Design/methodology/approach This paper focuses on the statistical inference of three defined MCB risk factors when cross-examined with Fama–French’s five factors: the market factor R m –R f , the size factor SMB (small minus big), the value factor HML (high minus low B/M), the profitability factor RMW (robust minus weak) and the investing factor CMA (conservative minus aggressive). Robustness checks are performed with the revised HML-Dev factor, as well as with daily data sets. Findings The inclusions of the MCB volatility risk factor, eit

Prompt: Build and evaluate 'Revisiting Fama–French’s asset pricing model with an MCB volatility risk factor' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
