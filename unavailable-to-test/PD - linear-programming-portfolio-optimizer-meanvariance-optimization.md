# PD - linear-programming-portfolio-optimizer-meanvariance-optimization (2023)

Paper: https://doi.org/10.1142/s0219024923500127

Paper claim (abstract/summary, unproven until replicated): In the Markowitz mean–variance portfolio optimization problem, the estimation of the inverse covariance matrix is not trivial and can even be intractable, especially when the dimension is very high. In this paper, we propose a linear-programming portfolio optimizer (LPO) to solve the Markowitz optimization problem in both low-dimensional and high-dimensional settings. Instead of directly estimating the inverse covariance matrix [Formula: see text], the LPO method estimates the portfolio weights [Formula: see text] through solving an [Formula: see text]-constrained optimization problem. Moreover, we further prove that the LPO estimator asymptotically yields the maximum expected return while preserving the risk constraint. To offer a practical insight into the LPO approach, we provide a comprehensive implementation procedure of estimating portfolio weights via the Dantzig selector with seq

Prompt: Build and evaluate 'A LINEAR-PROGRAMMING PORTFOLIO OPTIMIZER TO MEAN–VARIANCE OPTIMIZATION' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
