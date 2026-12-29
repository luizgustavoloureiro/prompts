# PD - stopping-rules-control-stock-pollutants (1992)

Paper: https://doi.org/10.1111/j.1939-7445.1992.tb00280.x

Paper claim (abstract/summary, unproven until replicated): A stock pollutant is defined as a residual waste that might accumulate over time. This paper examines some of the important distinctions between degradable and nondegradable stock pollutants and between nondegradable stock pollutants with known versus uncertain environmental cost. The latter case is examined using the more recent literature on stochastic control with Brownian motion. The presence of irreversibility and uncertainty is known to lead to more conservative investment rules and places a value on the preservation of options. In the case of a nondegradable stock pollutant with Brownian environmental cost, options are preserved by stopping accumulation at a lower level than in the corresponding certainty‐equivalent problem. The model presented in this paper permits the derivation of closed‐form stopping rules. For a simple numerical problem, the optimal nondegradable stock with B

Prompt: Build and evaluate 'STOPPING RULES AND THE CONTROL OF STOCK POLLUTANTS' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
