# PD - empirical-investigation-garch-option-pricing-model-hedging-performance (2003)

Paper: https://doi.org/10.1002/fut.10109

Paper claim (abstract/summary, unproven until replicated): In this article, we study the empirical performance of the GARCH option pricing model relative to the ad hoc Black‐Scholes (BS) model of Dumas, Fleming, and Whaley. Specifically, we investigate the empirical performance of the option pricing model based on the exponential GARCH (EGARCH) process of Nelson. Using S&P 500 options data, we find that the EGARCH model performs better than the ad hoc BS model both in terms of in‐sample valuation and out‐of‐sample forecasting. However, the superiority of out‐of‐sample performance EGARCH model over the ad hoc BS model is small and insignificant except in the case of deep‐out‐of‐money put options. The out‐performance diminishes as one lengthens the forecasting horizon. Interestingly, we find that the more complicated EGARCH model performs worse than the ad hoc BS model in hedging, irrespective of moneyness categories and hedging horizons. For at‐t

Prompt: Build and evaluate 'An empirical investigation of the GARCH option pricing model: Hedging performance' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
