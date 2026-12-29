# PD - macroeconomic-financial-volatility-spillovers-south-african-stock-mark (2026)

Paper: https://doi.org/10.24988/ije.1884442

Paper claim (abstract/summary, unproven until replicated): In recent years, the South African economy has experienced a period marked by heightened political and economic uncertainty, while simultaneously facing increasing global risks. This study examines the volatility spillover dynamics between key macroeconomic and financial variables-namely, exchange rate changes, oil price changes, interest rates, and CDS premium changes-and South African stock market indices at both the aggregate market and sectoral levels. In addition, potential asymmetric volatility effects arising under different risk regimes are analyzed. Empirical findings based on a VAR(1)–diagonal BEKK-GARCH (1,1) framework reveal that, relative to CDS premiums and interest rates, exchange rate and oil price shocks constitute the most dominant channels of volatility spillovers across both aggregate and sectoral indices. Moreover, during high-risk periods, volatility spillovers from

Prompt: Build and evaluate 'Macroeconomic and Financial Volatility Spillovers in the South African Stock Market: Sectoral Evidence from a VAR-Diagonal BEKK-GARCH Model' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
