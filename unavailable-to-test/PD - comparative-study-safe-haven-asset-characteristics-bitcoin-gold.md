# PD - comparative-study-safe-haven-asset-characteristics-bitcoin-gold (2025)

Paper: https://doi.org/10.17265/1548-6583/2025.04.004

Paper claim (abstract/summary, unproven until replicated): With the increasingly turbulent political situation and the outbreak of public health events without warning, it will not only affect people’s physical health, but also affect the global financial market, causing the market to fall into a huge crisis, thus leading to a continued decline in the worldwide economy. During periods of financial market turmoil, many investors fall into panic and urgently need a “haven” to protect their assets. With the rise of the digital economy, gold no longer seems to be the only safe-haven option. Bitcoin has gradually entered the investors’ field of vision. Some investors believe that Bitcoin can become an emerging safe-haven asset that is as important as or surpasses gold. Based on an analysis of the safe-haven properties of Bitcoin and gold during major political and historical events and public health events, this article will clarify which of the two 

Prompt: Build and evaluate 'Comparative Study on the Safe-Haven Asset Characteristics of Bitcoin and Gold' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
