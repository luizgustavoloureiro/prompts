# PD - forecasting-performance-implied-volatility-live-cattle-options-contrac (2004)

Paper: https://doi.org/10.1002/agr.20003

Paper claim (abstract/summary, unproven until replicated): This research examines the forecasting performance of implied volatility derived from nearby live cattle options contracts in predicting 1‐week volatility of nearby live cattle futures prices. Forecast evaluation is conducted from the perspective of an agribusiness risk manager. The methodology employed avoids overlapping forecast horizons and focuses on forecast errors, minimizing interpretive issues. Results suggest that implied volatility is a biased and inefficient forecast of 1‐week nearby live cattle futures price volatility. However, implied volatility encompasses all information provided by a time series alternative, and it has improved as a forecast over time. These findings provide insight to agribusiness risk managers on how to adjust for bias and inefficiency of implied volatility, and provide insight into their information content. [JEL/EconLit citations: Q130, Q140, G130.] 

Prompt: Build and evaluate 'The forecasting performance of implied volatility from live cattle options contracts: Implications for agribusiness risk management' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
