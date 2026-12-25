# PD - stock-exchange-volatility-forecasting-under-market-stress-midas (2021)

Paper: https://doi.org/10.1002/ijfe.2421

Paper claim (abstract/summary, unproven until replicated): This paper presents two different approaches of volatility forecasting. One is based on option‐implied volatility (IV), the other involves conducting time series methods using historical volatility. With that purpose, we study eight developed stock markets, offering implied volatility indexes for the 2008 financial crisis. We evaluated the 1 month out‐of‐sample volatility forecast performance of two statistical‐based models, Mixed Data Sampling (MIDAS) and GARCH, and compared the results with option‐implied volatility indexes. Our results suggest that MIDAS produce superior forecast performance compared to GARCH model and IV method. While options are not available for all assets, we believe that MIDAS model can be a sophisticated tool for researchers and analysts to forecast future volatility with its ability to process high‐frequency data.

Prompt: Build and evaluate 'Stock exchange volatility forecasting under market stress with MIDAS regression' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
