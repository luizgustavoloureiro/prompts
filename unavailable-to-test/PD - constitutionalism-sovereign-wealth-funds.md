# PD - constitutionalism-sovereign-wealth-funds (2017)

Paper: https://doi.org/10.1515/gj-2016-0018

Paper claim (abstract/summary, unproven until replicated): The aim of this article is to contextualise the study of Sovereign Wealth Funds within constitutionalism, which is construed as a limit to the exercise of power, whatever its source of inspiration. Sovereign Wealth Funds are investment funds that are owned by a sovereign government (this is the main difference from ordinary private investment funds). These funds are today major players on the global financial market and their role has increased since the start of the financial and economic crisis in 2008. This article analyses the influence of Sovereign Wealth Funds on several categories of constitutional law, such as sovereignty or the protection of fundamental rights, and suggests several remedies to improve the weak accountability and the responsibility of these funds. The final aim of this article is to prove that there can be no power without responsibility, which also applies to th

Prompt: Build and evaluate 'Constitutionalism and Sovereign Wealth Funds' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
