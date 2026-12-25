# PD - forecasting-power-volatility-index-evidence-indian-stock-market (2016)

Paper: https://doi.org/10.21013/jmss.v4.n1.p21

Paper claim (abstract/summary, unproven until replicated): Stock market volatility is a measure of risk in investment and it plays a key role in securities pricing and risk management. The paper empirically analyzes the relationship between India VIX and volatility in Indian stock market. India VIX is a measure of implied volatility which reflects markets’ expectation of future short-term stock market volatility. It is a volatility index based on the index option prices of Nifty. The study is based on time series data comprising of daily closing values of CNX Nifty 50 index comprising of 1656 observations from March 2009 to December 2015. The results of the study reveal that India VIX has predictive power for future short-term stock market volatility. It has higher forecasting ability for upward stock market movements as compared to downward movements. Therefore, it is more a bullish indicator. Moreover, the accuracy of forecasts provided by Ind

Prompt: Build and evaluate 'The Forecasting Power of the Volatility Index: Evidence from the Indian Stock Market' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
