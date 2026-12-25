# PD - optimizing-portfolio-management-mean-variance-optimization-python (2023)

Paper: https://doi.org/10.36676/irt.2023-v9i5-004

Paper claim (abstract/summary, unproven until replicated): Portfolio management refers to the process of managing a collection of investments, known as a portfolio, intending to achieve optimal risk-adjusted returns. Portfolio management involves selecting the appropriate mix of investments to achieve a specific financial objective, such as capital appreciation, income generation, or risk reduction. A portfolio manager is responsible for constructing and maintaining a portfolio that aligns with the investor's financial goals, risk tolerance, and investment preferences. This involves conducting research and analysis to identify investment opportunities, evaluating the risk-return tradeoffs of different assets, and monitoring the performance of the portfolio over time.Portfolio management offers several advantages to investors. One of the primary advantages of portfolio management is diversification. By investing in a range of assets such as stock

Prompt: Build and evaluate 'Optimizing Portfolio Management using Mean-Variance Optimization in Python' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
