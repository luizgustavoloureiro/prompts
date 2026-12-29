# PD - algorithmic-stock-trading-python (2023)

Paper: https://doi.org/10.22214/ijraset.2023.53571

Paper claim (abstract/summary, unproven until replicated): Nowadays, people have understood the importance of a passive income source after Covid and also due to the mass layoffs happening everywhere. The Stock Market is one such passive source of income for people where they can invest their money in shares of various companies for any amount of time they want. They can also trade shares, futures or options with their money to earn almost daily profits if you trade them correctly. As in this project know, people in this projectre actively participating in the stock market when they in this projectre working from home. Now when the offices have started calling their employees offline, people cannot actively watch the market. Due to this many people are losing out on profits even if their position is correct. To help people avoid such situations, in this project are developing a trading bot that will open, close or hold the positions in the stock

Prompt: Build and evaluate 'Algorithmic Stock Trading Using Python' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
