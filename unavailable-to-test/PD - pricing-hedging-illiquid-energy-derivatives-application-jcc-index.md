# PD - pricing-hedging-illiquid-energy-derivatives-application-jcc-index (2008)

Paper: https://doi.org/10.1002/fut.20296

Paper claim (abstract/summary, unproven until replicated): In this paper a simple strategy for pricing and hedging a swap on the Japanese crude oil cocktail (JCC) index is discussed. The empirical performance of different econometric models is compared in terms of their computed optimal hedge ratios, using monthly data on the JCC over the period January 2000–January 2006. An explanation to how to compute a bid/ask spread and to construct the hedging position for the JCC swap contract with variable oil volume is provided. The swap pricing scheme with backtesting and rolling regression techniques is evaluated. The empirical findings show that the price‐level regression model permits one to compute more precise optimal hedge ratios relative to its competing alternatives. © 2008 Wiley Periodicals, Inc. Jrl Fut Mark 28:464–487, 2008

Prompt: Build and evaluate 'Pricing and hedging illiquid energy derivatives: An application to the JCC index' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
