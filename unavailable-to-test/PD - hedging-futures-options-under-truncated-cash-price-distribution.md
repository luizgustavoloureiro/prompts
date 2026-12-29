# PD - hedging-futures-options-under-truncated-cash-price-distribution (1999)

Paper: https://doi.org/10.1017/s1074070800008762

Paper claim (abstract/summary, unproven until replicated): Many agricultural producers face cash price distributions that are effectively truncated at a lower limit through participation in farm programs designed to support farm prices and incomes. For example, the 1996 Federal Agricultural Improvement Act (FAIR) makes many producers eligible to obtain marketing loans which truncate their cash price realization at the loan rate, while allowing market prices to freely equilibrate supply and demand. This paper studies the effects of truncated cash price distributions on the optimal use of futures and options. The results show that truncation in the cash price distribution facing an individual producer provides incentives to trade options as well as futures. We derive optimal futures and options trading rules under a range of different truncation scenarios. Empirical results highlight the impacts of basis risk and yield risk on the optimal futures 

Prompt: Build and evaluate 'Hedging with Futures and Options under a Truncated Cash Price Distribution' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
