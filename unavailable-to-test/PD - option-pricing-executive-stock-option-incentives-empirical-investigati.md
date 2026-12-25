# PD - option-pricing-executive-stock-option-incentives-empirical-investigati (2011)

Paper: https://doi.org/10.1142/s0217595911003065

Paper claim (abstract/summary, unproven until replicated): This article investigates the valuation of executive stock options when the stock return volatility is governed by the general error distribution stochastic volatility model, involving both the features of the stock return volatility and the abnormal fluctuations of the stock price at the expiration date. We estimate the parameters in the general error distribution stochastic volatility model using the Markov Chain Monte Carlo method with Shanghai & Shenzhen 300 Index in China as a sample, and compare the executive stock option values calculated by Black-Scholes option pricing model and the option pricing model under general error distribution stochastic volatility model. The results show that the general error distribution stochastic volatility model has greater veracity in describing the volatility of stock market returns, and there is divergence between the two values estimated by Bla

Prompt: Build and evaluate 'OPTION PRICING AND EXECUTIVE STOCK OPTION INCENTIVES: AN EMPIRICAL INVESTIGATION UNDER GENERAL ERROR DISTRIBUTION STOCHASTIC VOLATILITY MODEL' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
