# PD - pricing-geometric-average-asian-options-risk-averse-markets (2026)

Paper: https://doi.org/10.3390/math14224136

Paper claim (abstract/summary, unproven until replicated): Considering that real financial markets are usually incomplete and exhibit risk aversion, this paper investigates the pricing of geometric-average fixed-strike Asian options in risk-averse markets. Assuming that the price of the underlying asset follows geometric Brownian motion, we adopt two risk measures, namely Value-at-Risk (VaR) and standard deviation (STD), and derive the pricing formulas for geometric-average fixed-strike Asian options via the terminal-value discounting method. Numerical analysis explores the effects of key parameters on option prices, including the underlying asset price S, strike price K, risk-free rate r, volatility σ, drift rate μ, and risk-aversion coefficient λ. Monte Carlo simulations confirm the validity of the obtained results. The proposed pricing formulas are derived under fewer explicitly imposed assumptions than those of the classical Black–Scholes fr

Prompt: Build and evaluate 'Pricing of Geometric Average Asian Options in Risk-Averse Markets' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
