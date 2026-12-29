# PD - further-analysis-putcall-parity-implied-riskfree-interest-rate (1991)

Paper: https://doi.org/10.1111/j.1475-6803.1991.tb00659.x

Paper claim (abstract/summary, unproven until replicated): In this paper the put‐call parity implied riskless rate of borrowing and lending is re‐examined. Using a rigorous model, it is shown that, given the level of an observable proxy of the risk‐free rate of lending (T‐bill rates, for example), the put‐call parity provides an opportunity to borrow at rates substantially below the market rate of lending. This is especially true when high interest rates prevail. The major conclusion is either that American option prices may invalidate the parity, or that option markets are not as frictionless as one might wish.

Prompt: Build and evaluate 'FURTHER ANALYSIS OF THE PUT‐CALL PARITY IMPLIED RISK‐FREE INTEREST RATE' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
