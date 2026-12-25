# PD - bayesian-forecasting-valueatrisk-expected-shortfall-cryptocurrency-mar (2025)

Paper: https://doi.org/10.1002/asmb.2926

Paper claim (abstract/summary, unproven until replicated): Cryptocurrencies exhibit high volatility, emphasizing the importance of accurately measuring tail risk in their markets. This research incorporates a threshold‐switching mechanism into Taylor's ES‐CAViaR models that unveil features such as asymmetry and jump phenomena. These enhancements effectively capture the diverse tail risks of cryptocurrencies while enabling the simultaneous forecasting of both Value‐at‐Risk (VaR) and Expected Shortfall (ES). The proposed models incorporate two types of functions to address the VaR and ES nexus with the option to use the rolling standard deviation of returns as a short‐term volatility proxy as a regressor. We estimate the parameters and forecast tail risk within a Bayesian framework. Taking the two largest cryptocurrencies by market capitalization, Bitcoin and Ethereum, we assess the one‐step‐ahead forecasting performance over a four‐year out‐of‐sa

Prompt: Build and evaluate 'Bayesian Forecasting of Value‐at‐Risk and Expected Shortfall in Cryptocurrency Markets: A Nonlinear Semi‐Parametric Framework' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
