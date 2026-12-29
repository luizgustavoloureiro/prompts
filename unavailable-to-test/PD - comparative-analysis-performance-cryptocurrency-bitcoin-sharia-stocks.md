# PD - comparative-analysis-performance-cryptocurrency-bitcoin-sharia-stocks (2025)

Paper: https://doi.org/10.35912/josfe.v1i2.3811

Paper claim (abstract/summary, unproven until replicated): Purpose: This study aims to analyze and compare the performance of Bitcoin, JII (Jakarta Islamic Index) stocks, and ANTAM gold as investment alternatives from 2019 to 2023. Methodology/approach: A quantitative approach with a comparative method was used, utilizing secondary time series data. Monthly closing prices of Bitcoin, JII stocks, and ANTAM gold from 2019-2023 were analyzed. The study used saturated sampling with 180 data points. Parametric (One-Way ANOVA) and non-parametric (Kruskal-Wallis) tests were applied, depending on data normality and homogeneity. Results/findings: The study found no significant difference in returns between Bitcoin, JII stocks, and ANTAM gold (p = 0.412 > 0.05). However, a significant difference was observed in risk levels (p = 0.00 < 0.05), with Bitcoin being the riskiest. Performance analysis via the Sharpe and Treynor indices showed Bitcoin as the best

Prompt: Build and evaluate 'Comparative Analysis of the Performance of Cryptocurrency Bitcoin, Sharia Stocks, and Gold as Investment Alternative' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
