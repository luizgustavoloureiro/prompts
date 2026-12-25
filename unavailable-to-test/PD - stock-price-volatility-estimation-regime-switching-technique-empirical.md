# PD - stock-price-volatility-estimation-regime-switching-technique-empirical (2021)

Paper: https://doi.org/10.3390/math9141595

Paper claim (abstract/summary, unproven until replicated): Volatility is the degree of variation in the stock price over time. The stock price is volatile due to many factors, such as demand, supply, economic policy, and company earnings. Investing in a volatile market is riskier for stock traders. Most of the existing work considered Generalized Auto-regressive Conditional Heteroskedasticity (GARCH) models to capture volatility, but this model fails to capture when the volatility is very high. This paper aims to estimate the stock price volatility using the Markov regime-switching GARCH (MSGARCH) and SETAR model. The model selection was carried out using the Akaike-Informations-Criteria (AIC) and Bayesian-Information Criteria (BIC) metric. The performance of the model is evaluated using the Root mean square error (RMSE) and mean absolute percentage error (MAPE) metric. We have found that volatility estimation using the MSGARCH model performed b

Prompt: Build and evaluate 'Stock Price Volatility Estimation Using Regime Switching Technique-Empirical Study on the Indian Stock Market' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
