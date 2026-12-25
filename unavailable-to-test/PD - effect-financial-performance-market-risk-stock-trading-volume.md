# PD - effect-financial-performance-market-risk-stock-trading-volume (2026)

Paper: https://doi.org/10.55927/fjmr.v5i2.19

Paper claim (abstract/summary, unproven until replicated): This study aims to examine the effect of financial performance and market risk on stock trading volume. Financial performance is proxied by liquidity, solvency, activity, profitability, and earnings growth, while market risk is measured by stock beta. The research employs a quantitative approach using secondary data obtained from the Indonesia Stock Exchange and analyzed through multiple linear regression with SPSS version 25. The results indicate that liquidity, profitability, and market risk have a negative and significant effect on stock trading volume, while activity has a positive and significant effect. Meanwhile, solvency and earnings growth do not have a significant effect. Simultaneously, all independent variables significantly affect stock trading volume; however, the explanatory power of the model remains relatively limited. These findings suggest that investors respond select

Prompt: Build and evaluate 'The Effect of Financial Performance and Market Risk on Stock Trading Volume' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
