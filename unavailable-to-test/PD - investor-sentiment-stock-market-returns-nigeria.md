# PD - investor-sentiment-stock-market-returns-nigeria (2026)

Paper: https://doi.org/10.56201/ijefm.v11.no9.2026.pg20.32

Paper claim (abstract/summary, unproven until replicated): The Nigerian bourse is characterized by continual volatility and unpredictability that traditional macroeconomic models have failed to sufficiently explain this phenomenon. It is against this backdrop that this study examines the impact of investor sentiment on stock market returns in Nigeria. To achieve this, the study built an investor sentiment index (IVSI) using a Principal Component Analysis (PCA). It relied on the ex post facto research design to collated 38 observations of annual time series data spanning 1986 to 2024. Econometric analysis was conducted using descriptive statistics, the Augmented Dickey-Fuller unit root test, and ARCH/GARCH models, with a significance level of 5%. The results indicated that investor sentiment significantly affected stock market returns. Nevertheless, the GARCH model showed positive and significant volatility persistence, implying that past volatil

Prompt: Build and evaluate 'Investor Sentiment and Stock Market Returns in Nigeria' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
