# PD - empirical-performance-stochastic-volatility-option-pricing-models (2021)

Paper: https://doi.org/10.1142/s2424786320500565

Paper claim (abstract/summary, unproven until replicated): This paper examines the empirical performance of four stochastic volatility option pricing models: Heston, Heston[Formula: see text], Bates and Heston–Hull–White. To compare these models, we use individual stock options data from January 1996 to August 2014. The comparison is made with respect to pricing and hedging performance, implied volatility surface and risk-neutral return distribution characteristics, as well as performance across industries and time. We find that the Heston model outperforms the other models in terms of in-sample pricing, whereas Heston[Formula: see text] model outperforms the other models in terms of out-of-sample hedging. This suggests that taking jumps or stochastic interest rates into account does not improve the model performance after accounting for stochastic volatility. We also find that the model performance deteriorates during the crises as well as when

Prompt: Build and evaluate 'Empirical performance of stochastic volatility option pricing models' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
