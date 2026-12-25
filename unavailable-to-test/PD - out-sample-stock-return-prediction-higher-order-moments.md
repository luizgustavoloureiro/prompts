# PD - out-sample-stock-return-prediction-higher-order-moments (2018)

Paper: https://doi.org/10.1142/s0219024918500437

Paper claim (abstract/summary, unproven until replicated): We analyze variance, skewness and kurtosis risk premia and their option-implied and realized components as predictors of excess market returns and of the cross-section of stock returns. We find that the variance risk premium is the only moment-based variable to predict S&P 500 index excess returns, with a monthly out-of-sample [Formula: see text] above 6% for the period between 2001 and 2014. Nonetheless, all aggregate moment-based variables are effective in predicting the cross-section of stock returns. Self-financed portfolios long on the stocks least exposed to the aggregate moment-based variable and short on the stocks most exposed to it achieve positive and significant Carhart 4-factor alphas and a considerably higher Sharpe ratio than the S&P 500 index, with positive skewness.

Prompt: Build and evaluate 'OUT-OF-SAMPLE STOCK RETURN PREDICTION USING HIGHER-ORDER MOMENTS' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

## Exact rules to implement
State the exact signal, entry/exit, universe, rebalance schedule, position sizing and every parameter with its default and the range you will test; flag any rule the paper leaves ambiguous and the choice you made. Costs: fees+spread+slippage at {0,5,10,25} bps per trade (intraday/options/perps: state bps, funding, borrow and latency separately); financing on any leverage at T-bill+spread. Gross and net both reported.

## Deterministic backtest
Deterministic, unit-tested implementation (fixed seed, next-bar fills, adjusted prices, no look-ahead in features, universe or corporate actions; signal uses only data <= t). Unit tests for signal, sizing, rebalance and endpoint/special cases. State sample, survivorship handling, and every ambiguity vs the paper.

## Results table (required)
Strategy vs benchmark (SPY / equal-weight / classic baseline as appropriate): total return, CAGR, volatility, Sharpe, Sortino, max drawdown, Calmar, win rate, turnover, number of trades, average/max exposure, benchmark return/Sharpe, and gross vs net of fees, spread, slippage and financing/borrow.

## Validation
In-sample vs out-of-sample/walk-forward split, parameter sensitivity across the stated ranges (full grid, not just the winner), regime/subperiod breakdown, and multiple-testing awareness (how many variants were tried). Output the equity curve and drawdown series (data + chart) for strategy vs benchmark.

## Verdict and kill criteria
State kill criteria before running: what net out-of-sample result means the strategy fails. Compare your net result with the paper's claimed result and explain the gap (costs, sample, universe, look-ahead, multiple testing, exposure/beta rather than alpha). Skeptical note: headline performance in the abstract looks extraordinary; treat as unproven until replicated after costs.
