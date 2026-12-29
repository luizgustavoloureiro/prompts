# PD - switching-asymmetric-garch-options-volatility-index (2004)

Paper: https://doi.org/10.1002/fut.10114

Paper claim (abstract/summary, unproven until replicated): Few proposed types of derivative securities have attracted as much attention and interest as option contracts on volatility. Grunbichler and Longstaff (1996) is the only study that proposes a model to value options written on a volatility index. Their model, which is based on modeling volatility as a GARCH process, does not take into account the switching regime and asymmetry properties of volatility. We show that the Grunbichler and Longstaff (1996) model underprices a three‐month option by about 10%. A Switching Regime Asymmetric GARCH is used to model the generating process of security returns. The comparison between the switching regime model and the traditional uni‐regime model among GARCH, EGARCH, and GJR‐GARCH demonstrates that a switching regime EGARCH model fits the data best. Next, the values of European call options written on a volatility index are computed using Monte Carlo 

Prompt: Build and evaluate 'Switching asymmetric GARCH and options on a volatility index' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
