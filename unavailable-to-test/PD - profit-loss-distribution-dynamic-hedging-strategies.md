# PD - profit-loss-distribution-dynamic-hedging-strategies (1999)

Paper: https://doi.org/10.1142/s0219024999000108

Paper claim (abstract/summary, unproven until replicated): Hedging a derivative security with non-risk-neutral number of shares leads to portfolio profit or loss. Unlike in the Black–Scholes world, the net present value of all future cash flows till maturity is no longer deterministic, and basis risk may be present at any time. The key object of our analysis is probability distribution of future P & L conditioned on the present value of the underlying. We consider time dynamics of this probability distribution for an arbitrary hedging strategy. We assume log-normal process for the value of the underlying asset and use convolution formula to relate conditional probability distribution of P & L at any two successive time moments. It leads to a simple PDE on the probability measure parameterized by a hedging strategy. For risk-neutral replication the P & L probability distribution collapses to a delta-function at the Black–Scholes price of the cont

Prompt: Build and evaluate 'ON THE PROFIT AND LOSS DISTRIBUTION OF DYNAMIC HEDGING STRATEGIES' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
