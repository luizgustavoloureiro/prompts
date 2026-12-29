# PD - fuzzy-valueatrisk-accounting-market-liquidity (2001)

Paper: https://doi.org/10.1111/j.0391-5026.2001.00058.x

Paper claim (abstract/summary, unproven until replicated): In this paper we present a value‐at‐risk measure which accounts for market liquidity. We show that taking into account market liquidity implies a decoupling of valuation of long and short positions. We present a pricing model, named fuzzy measure model, that yields different values for positions of different sign and that can be usefully exploited to account for liquidity risk. This methodology is well‐suited to price options when the distribution of the underlying asset is not known precisely, as in the case of implied options in corporate claims or real options. As an example, we apply our pricing technique to an option based model of value‐at‐risk, in line with the Merton and Perold approach, and we recover different value‐at‐risk figures for long and short positions. (J.E.L.: C00, D81, G12).

Prompt: Build and evaluate 'Fuzzy Value‐at‐risk: Accounting for Market Liquidity' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
