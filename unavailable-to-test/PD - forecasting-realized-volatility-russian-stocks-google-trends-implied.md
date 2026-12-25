# PD - forecasting-realized-volatility-russian-stocks-google-trends-implied (2019)

Paper: https://doi.org/10.17073/2072-1633-2019-1-79-88

Paper claim (abstract/summary, unproven until replicated): This work proposes to forecast the Realized Volatility (RV) and the Value-at-Risk (VaR) of the most liquid Russian stocks using GARCH, ARFIMA and HAR models, including both the implied volatility computed from options prices and Google Trends data. The in-sample analysis showed that only the implied volatility had a significant effect on the realized volatility across most stocks and estimated models, whereas Google Trends did not have any significant effect. The outof-sample analysis highlighted that models including the implied volatility improved their forecasting performances, whereas models including internet search activity worsened their performances in several cases. Moreover, simple HAR and ARFIMA models without additional regressors often reported the best forecasts for the daily realized volatility and for the daily Value-at-Risk at the 1 % probability level, thus showing that

Prompt: Build and evaluate 'Forecasting Realized Volatility of Russian stocks using Google Trends and Implied Volatility' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
