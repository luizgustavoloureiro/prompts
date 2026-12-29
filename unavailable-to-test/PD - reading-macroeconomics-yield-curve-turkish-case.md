# PD - reading-macroeconomics-yield-curve-turkish-case (2019)

Paper: https://arxiv.org/abs/1912.12351

Paper claim (abstract/summary, unproven until replicated): This paper aims to analyze the relationship between yield curve -being a line of the interests in various maturities at a given time- and GDP growth in Turkey. The paper focuses on analyzing the yield curve in relation to its predictive power on Turkish macroeconomic dynamics using the linear regression model. To do so, the interest rate spreads of different maturities are used as a proxy of the yield curve. Findings of the OLS regression are similar to that found in the literature and supports the positive relation between slope of yield curve and GDP growth in Turkey. Moreover, the predicted values of the GDP growth from interest rate spread closely follow the actual GDP growth in Turkey, indicating its predictive power on the economic activity.

Prompt: Build and evaluate 'Reading Macroeconomics From the Yield Curve: The Turkish Case' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
