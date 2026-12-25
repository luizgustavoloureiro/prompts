# PD - term-structure-bond-market-liquidity-its-implications-expected (2010)

Paper: https://doi.org/10.1017/s0022109010000700

Paper claim (abstract/summary, unproven until replicated): Previous studies of Treasury market illiquidity span short time periods and focus on particular maturities. In contrast, we study the time series of illiquidity for different maturities over an extended period of time. We also compare time-series determinants of on-the-run and off-the-run illiquidity. Illiquidity increases and the difference between spreads of long- and short-term bonds significantly widens during recessions, suggesting a “flight to liquidity,” wherein investors shift into the more liquid short-term bonds during economic contractions. Macroeconomic variables such as inflation and federal funds rates forecast off-the-run illiquidity significantly but have only modest forecasting ability for on-the-run illiquidity. Bond returns across maturities are forecastable by off-the-run but not on-the-run bond illiquidity. Thus, off-the-run illiquidity, by reflecting macro shocks fi

Prompt: Build and evaluate 'The Term Structure of Bond Market Liquidity and Its Implications for Expected Bond Returns' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
