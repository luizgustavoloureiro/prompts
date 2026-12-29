# PD - algo-trading-statistical-learning-optimizing-sharpe-ratio-drawdown (2021)

Paper: https://doi.org/10.35940/ijrte.d6585.1110421

Paper claim (abstract/summary, unproven until replicated): Modernization in computers and Machine Learning have created new opportunities for improving the methods involved in trading, Changes have been noticed parallelly at the level of investment decisions, and at the faster executions of trades via algorithms. Nowadays 90% of the trades are placed by algorithms, to execute a transaction, algorithms that follow a trend and construct a set of instructions are used in algorithmic trading. It executes the trades more precisely by precluding the effect of human feelings on trading. It all started way back in the 20th century and nowadays it’s becoming more and more competitive, with more big players entering the market every day. Our research aims to advance the market revolution by developing an Algorithmic Trading approach that will automatically trade user strategies alongside its own algorithms for intraday trading based on different market co

Prompt: Build and evaluate 'Algo-Trading using Statistical Learning and Optimizing Sharpe Ratio and Drawdown' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
