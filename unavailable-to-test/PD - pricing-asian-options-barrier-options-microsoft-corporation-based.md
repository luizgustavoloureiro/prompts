# PD - pricing-asian-options-barrier-options-microsoft-corporation-based (2023)

Paper: https://doi.org/10.54691/bcpbm.v37i.3563

Paper claim (abstract/summary, unproven until replicated): In the current unstable financial market, option is a popular financial tool to hedge the risk of the underlying asset. Compared with the vanilla options, the exotic options can deal with the more complex requirements of investors. This paper focus on evaluating the Asian options and barrier options based on the data simulated from the Microsoft Corporation. This paper has three main research findings: the first is that it prices the Asian options and four types of the barrier options; the second is that it illustrates the reason for the price difference among the European options, the Asian options and barrier options with the help of payoff diagrams; the third is that it is explain the relationship between these two exotic options and the parameters used in the simulation. This paper would help investors better understanding the difference between the Asian options and barrier options 

Prompt: Build and evaluate 'Pricing of Asian Options and Barrier Options for The Microsoft Corporation Based on Monte-Carlo Simulation' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
