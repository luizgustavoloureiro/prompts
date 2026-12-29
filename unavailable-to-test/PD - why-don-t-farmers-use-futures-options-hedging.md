# PD - why-don-t-farmers-use-futures-options-hedging (2025)

Paper: https://doi.org/10.1002/fut.22610

Paper claim (abstract/summary, unproven until replicated): Agricultural producers face significant price risk, yet studies consistently find farmers use futures and options much less than predicted by optimal hedging models. Using nationally representative farm‐level data, we investigate two underexplored factors that can affect the use of exchange‐traded derivatives: historical basis risk and cash constraints. We show that corn and soybean farms located in counties that experienced a large, negative change in the corn basis between planting and harvest (a negative basis shock ) in the last 5 years are less likely to use futures contracts (6–12 percentage points) and options contracts (3–18 percentage points), but have a greater likelihood of marketing contract use (14–24 percentage points). We also find that farms with greater cash constraints ( lower cash holdings ) are less likely to use futures and options. We show that crop insurance, stora

Prompt: Build and evaluate 'Why Don't Farmers Use Futures and Options for Hedging? An Examination of Historical Basis Risk and Cash Constraints' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
