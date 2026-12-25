# PD - modelling-daily-price-volatility-south-africa-property-stock (2022)

Paper: https://doi.org/10.15641/jarer.v7i2.1144

Paper claim (abstract/summary, unproven until replicated): The study examined the volatility of the daily market price of listed property stocks on the Johannesburg Stock Exchange (JSE) for a 10year period (2008-2017). The study used daily prices from January 2, 2008 to December 29, 2017 of twelve (12) quoted property companies out of the twenty-seven (27) listed on Johannesburg Stock Exchange (SA REIT Association, 2020). The study computed the average daily price of the selected (12) property stocks and was used as a proxy for the daily market price for the property stock market in the analysis. The study modelled SA-REIT market price volatility using generalised autoregressive conditional heteroskedasticity (GARCH 1, 1). The GARCH model reported that the previous day's information of both the daily market price (ARCH term) and the volatility (GARCH term) have a positive and significant (p<.05) effect on the current day’s daily market price vol

Prompt: Build and evaluate 'Modelling of Daily Price Volatility of South Africa Property Stock Market Using GARCH Analysis' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
