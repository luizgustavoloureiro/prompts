# PD - forecasting-bitcoin-futures-lasso-bma-two-step-predictor (2023)

Paper: https://doi.org/10.1177/21582440231151652

Paper claim (abstract/summary, unproven until replicated): After Bitcoin futures were introduced by the Chicago Mercantile Exchange in December 2017, their trading volume has stayed in an uptrend due to speculation, though the scale is still small compared to other traditional futures. As increasing trading indicates more attention and the presence of institutional traders, there exists a need for reliable return and variance forecasts of Bitcoin futures contracts. Therefore, this paper first applies LASSO to pick out best-fitting predictors by shrinking the dimension of a universe of potential determinants sourced from intraday Bitcoin spot trades and daily futures variables. Then, a second round of predictor selection is conducted via Bayesian model averaging so that the modeling uncertainty can be mitigated. We find that factors standing out from this two-step procedure possess a strong predictive power for Bitcoin futures return and volatili

Prompt: Build and evaluate 'Forecasting Bitcoin Futures: A Lasso-BMA Two-Step Predictor Selection for Investment and Hedging Strategies' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
