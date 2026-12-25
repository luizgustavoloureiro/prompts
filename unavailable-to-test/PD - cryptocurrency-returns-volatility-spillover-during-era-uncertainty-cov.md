# PD - cryptocurrency-returns-volatility-spillover-during-era-uncertainty-cov (2026)

Paper: https://doi.org/10.2298/pan230915001b

Paper claim (abstract/summary, unproven until replicated): This study investigates the volatility of cryptocurrencies during the uncertainty created by COVID-19 and the Chicago Board Options Exchange Volatility Index (VIX). Hence, the relationship between cryptocurrencies in the pre- and post-COVID-19 era was introduced into a mean equation that applied the VAR (1)-BEKK GARCH-M (1,1) method to the eight largest market volume cryptocurrencies. Descriptive statistics show the Dogecoin has the most volatility, BNB has the highest return, and BTC has the lowest volatility. Due to the lag in its return during the pre-COVID-19 time frame, BTC harms other coins’ returns. Other coins’ returns, including their own, are increased by the Dogecoin’s one-period lagged return. Notably, only BNB, XLM, and XRP were statistically significantly impacted by VIX spikes. This study highlights the fact that cryptocurrencies experience first-instance (average) volatil

Prompt: Build and evaluate 'Cryptocurrency returns and volatility spillover during an era of uncertainty: COVID-19 and VIX' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
