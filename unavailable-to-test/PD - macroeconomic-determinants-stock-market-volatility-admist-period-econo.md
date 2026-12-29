# PD - macroeconomic-determinants-stock-market-volatility-admist-period-econo (2024)

Paper: https://doi.org/10.57233/gujaf.v5i2.25

Paper claim (abstract/summary, unproven until replicated): The goal of liberalizing the Nigerian stock market was to improve its performance and increase market efficiency. Nonetheless, it appears that the onset of Nigeria's 2016 economic downturn has skewed the degree to which these macroeconomic factors influence volatility on the Nigerian Stock Exchange. Using monthly data from February 2010 to September 2022, the study investigated how the economic slump affected the connection between macroeconomic factors and stock market volatility in Nigeria. The exchange rate and stock market liberalization are the macroeconomic factors that are being studied. The time series data was subjected to the Philip Perron (PP) and Augmented Dickey Fuller (ADF) unit root tests. The ARCH LM tests was also carried out and the EGARCH model was estimated under the assumption on normally distributed. The ARCH tests results revealed that there exists ARCH effects in 

Prompt: Build and evaluate 'MACROECONOMIC DETERMINANTS AND STOCK MARKET VOLATILITY ADMIST THE PERIOD OF ECONOMIC RECESSION IN NIGERIA' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
