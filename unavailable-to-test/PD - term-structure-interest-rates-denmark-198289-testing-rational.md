# PD - term-structure-interest-rates-denmark-198289-testing-rational (1993)

Paper: https://doi.org/10.1111/j.1467-8586.1993.tb00553.x

Paper claim (abstract/summary, unproven until replicated): In this paper we examine whether the rational expectations/constant liquidity premium‐theory can explain the Danish term structure of interest rates during the 1980s. Three types of tests will be conducted: a single‐equation regression test, a volatility‐test, and tests based on a cointegrated VAR‐model. All these tests remain valid even if interest rates individually follow non‐stationary stochastic processes. In contrast to most other empirical studies of the term structure, the evidence generally supports the rational expectations/constant liquidity premium‐theory.

Prompt: Build and evaluate 'THE TERM STRUCTURE OF INTEREST RATES IN DENMARK 1982–89: TESTING THE RATIONAL EXPECTATIONS/CONSTANT LIQUIDITY PREMIUM THEORY' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
