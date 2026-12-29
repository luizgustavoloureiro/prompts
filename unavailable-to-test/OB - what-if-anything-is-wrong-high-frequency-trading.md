# OB - what-if-anything-is-wrong-high-frequency-trading (2022)

Paper: https://doi.org/10.1007/s10551-022-05145-7

Paper claim (abstract/summary, unproven until replicated): This essay examines three potential arguments against high-frequency trading and offers a qualified critique of the practice. In concrete terms, it examines a variant of high-frequency trading that is all about speed—low-latency trading—in light of moral issues surrounding arbitrage, information asymmetries, and systemic risk. The essay focuses on low-latency trading and the role of speed because it also aims to show that the commonly made assumption that speed in financial markets is morally neutral is wrong. For instance, speed is a necessary condition for low-latency trading’s potential to cause harm in “flash crashes.” On the other hand, it also plays a crucial role in a Lockean defense against low-latency trading being wasteful developed in this essay. Finally, this essay discusses the implications of these findings for related high-frequency trading techniques like futures arbitrag

Prompt: Build and evaluate 'What (If Anything) is Wrong with High-Frequency Trading?' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
