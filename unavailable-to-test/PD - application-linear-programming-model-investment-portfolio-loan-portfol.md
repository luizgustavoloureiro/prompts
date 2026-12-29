# PD - application-linear-programming-model-investment-portfolio-loan-portfol (2025)

Paper: https://doi.org/10.51505/ijebmr.2025.9529

Paper claim (abstract/summary, unproven until replicated): Optimizing investment and loan portfolios is paramount for institutions aiming to maximize returns while mitigating risks. Linear programming (LP) as a mathematical optimization technique, offers a structured approach to address these challenges by determining the best allocation of limited resources under given constraints. Despite its advantages, the application of LP in financial portfolio optimization is not without challenges. The accuracy of LP models heavily relies on the precision of input data, such as expected returns, risk assessments, and correlation coefficients. Extant literature had shown how linear programming models can be used to optimize output in non-financial sectors such manufacturing, while literature on its application in investment portfolio planning and loan portfolio in investment and loan planning is scanty. This study explored the application of Linear progra

Prompt: Build and evaluate 'Application of Linear Programming Model in Investment Portfolio and Loan Portfolio Optimization' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
