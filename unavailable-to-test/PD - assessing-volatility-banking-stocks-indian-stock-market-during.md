# PD - assessing-volatility-banking-stocks-indian-stock-market-during (2021)

Paper: https://doi.org/10.5958/2249-7323.2021.00017.1

Paper claim (abstract/summary, unproven until replicated): The present study examines at modelling and forecasting the volatility of the Nifty, Sensex, Nifty Bank index, and five banking stocks in the Indian stock market, including HDFC Bank, ICICI Bank, Axis Bank, Kotak Bank, and SBI Bank, using regular data from January 26th, 2019 to January 25th, 2021, spanning both the period before and after the COVID-19 pandemic. The first positive case in India was recorded on January 27, 2020. The Nifty, Sensex, Nifty Bank index and five banking stocks: HDFC Bank, ICICI Bank, Axis Bank, Kotak Bank, and SBI Bank return volatility for the Indian stock market are investigated using GARCH, EGARCH, and TGARCH models. The aim of this study is to look at the Indian stock market's volatility characteristics, such as clustering volatility, leverage impact, and risk premium. Positive and negative shocks have different effects on the volatility of the Nifty, Sensex

Prompt: Build and evaluate 'Assessing volatility in the banking stocks in Indian stock market during the Covid-19 pandemic: Using arch/garch models' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
