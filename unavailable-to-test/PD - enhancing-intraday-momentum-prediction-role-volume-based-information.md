# PD - enhancing-intraday-momentum-prediction-role-volume-based-information (2026)

Paper: https://doi.org/10.3390/ijfs14020047

Paper claim (abstract/summary, unproven until replicated): This study introduces a novel intraday volume-based uncertainty (IVU) proxy—the ratio of opening-half-hour volume to total volume of the preceding seven intervals—to predict final half-hour return direction in the Chinese stock market. Using threshold regression, we identify a statistically significant IVU critical value of 0.476225 (p < 0.001), which splits the sample into distinct uncertainty regimes. Logistic regression incorporating this threshold reveals that the joint condition of high opening volume and low IVU (high uncertainty) significantly amplifies the predictive power of initial returns, achieving 63.04% accuracy in the high-uncertainty, high-volume regime. XGBoost further captures complex non-linear interactions, with IVU-related features ranking among the most important predictors and achieving 71.43% out-of-sample accuracy under high-volume, high-uncertainty conditions. A

Prompt: Build and evaluate 'Enhancing Intraday Momentum Prediction: The Role of Volume-Based Information Uncertainty in the Chinese Stock Market' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
