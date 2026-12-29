# PD - convertible-bond-pricing-based-monte-carlo-simulation (2025)

Paper: https://doi.org/10.61784/tsshr3131

Paper claim (abstract/summary, unproven until replicated): Convertible bonds, as a novel financing instrument, possess dual characteristics of both conventional bonds and options due to the inclusion of clauses with American option-like features such as conversion, redemption, putback, and conversion price adjustment. Therefore, the pricing of convertible bonds is of considerable importance. This study has gathered a substantial amount of relevant industry data. For accuracy considerations, this paper employs the Random Forest algorithm and LightGBM algorithm to predict the probability and price of triggering downward adjustment clauses, achieving a classification accuracy of 60.162% and a regression goodness of fit of 0.757. Subsequently, Monte Carlo simulation was utilized for convertible bond pricing prediction, resulting in the calculation of MAPE values for two convertible bonds of 5.15% and 9.6%, respectively, indicating the model's high a

Prompt: Build and evaluate 'CONVERTIBLE BOND PRICING BASED ON MONTE CARLO SIMULATION' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
