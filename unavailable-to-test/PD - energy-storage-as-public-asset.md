# PD - energy-storage-as-public-asset (2020)

Paper: https://arxiv.org/abs/2005.01402

Paper claim (abstract/summary, unproven until replicated): Energy storage has exhibited great potential in providing flexibility in power system to meet critical peak demand and thus reduce the overall generation cost, which in turn stabilizes the electricity prices. In this work, we exploit the opportunities for the independent system operator (ISO) to invest and manage storage as public asset, which could systematically provide benefits to the public. Assuming a quadratic generation cost structure, we apply parametric analysis to investigate the ISO's problem of economic dispatch, given variant quantities of storage investment. This investment is beneficial to users on expectation. However, it may not necessarily benefit everyone. We adopt the notion of marginal system cost impact (MCI) to measure each user's welfare and show its relationship with the conventional locational marginal price. We find interesting convergent characteristics for MC

Prompt: Build and evaluate 'Energy Storage as Public Asset' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
