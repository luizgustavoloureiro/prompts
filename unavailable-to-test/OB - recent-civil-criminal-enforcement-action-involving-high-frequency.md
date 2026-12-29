# OB - recent-civil-criminal-enforcement-action-involving-high-frequency (2015)

Paper: https://doi.org/10.1108/joic-01-2015-0017

Paper claim (abstract/summary, unproven until replicated): Purpose – To alert high frequency trading firms to the increased regulation and prosecution of manipulative trading practices during 2014 and early 2015. Design/methodology/approach – Reviews four significant proceedings against high frequency trading firms (and/or individuals employed by such firms) and other developments from the relevant government agencies as a possible preview of the enforcement and prosecution of high frequency trading practices in 2015. Provides advice to high frequency trading firms on how to decrease the risk of regulatory or criminal actions against them in this changing environment. Findings – Although the focus on high frequency trading has only recently begun to intensify, firms should be aware of the increased enforcement activity of the past year. These actions, both regulatory and criminal, have already resulted in large penalties and have helped initiate

Prompt: Build and evaluate 'Recent civil and criminal enforcement action involving high frequency trading' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
