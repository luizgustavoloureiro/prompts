# PD - options-troubled-stock (2013)

Paper: https://doi.org/10.1002/fut.21616

Paper claim (abstract/summary, unproven until replicated): This study uses equilibrium arguments to derive closed‐form solutions for the price of European call and put options written on an individual stock when shareholders might lose all their claims on the firm. The stock price accounts for both a random probability of bankruptcy and a random probability of remaining a going concern. With a random probability of bankruptcy, shareholders lose all their claims in the firm. With a random probability of remaining a going concern, the stock price is lognormal as in the Black–Scholes model. The bankruptcy probability is correlated with aggregated wealth if the bankruptcy risk is systematic. The model is consistent with a bankruptcy probability negatively correlated with the firm's stock price. If the bankruptcy probability of a given firm increases then its stock price decreases which leads to the value of the call options written on that stock to 

Prompt: Build and evaluate 'Options on Troubled Stock' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
