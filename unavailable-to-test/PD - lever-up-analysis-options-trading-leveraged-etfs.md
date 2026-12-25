# PD - lever-up-analysis-options-trading-leveraged-etfs (2024)

Paper: https://doi.org/10.1002/fut.22502

Paper claim (abstract/summary, unproven until replicated): We examine options trading in leveraged Exchange‐Traded Funds (ETFs) and their impact on the performance of the underlying funds. Using implied volatility innovations in call and put options, we demonstrate that option signals from leveraged ETFs are robust predictors of the underlying ETFs' performance. While both levered and unlevered option signals forecast ETF returns, the levered signal is more pronounced in both magnitude and relevance. This predictivity power primarily stems from inverse leveraged ETFs and during economic downturns. Furthermore, we use the leveraged ETF option signals to develop a trading strategy that produces an average abnormal performance of 1.13% per month.

Prompt: Build and evaluate 'Lever up! An analysis of options trading in leveraged ETFs' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
