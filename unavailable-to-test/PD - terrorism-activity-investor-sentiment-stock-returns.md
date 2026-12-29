# PD - terrorism-activity-investor-sentiment-stock-returns (2010)

Paper: https://doi.org/10.1016/j.rfe.2010.01.001

Paper claim (abstract/summary, unproven until replicated): Motivated by the literature on investor sentiment and assuming that terrorist activity influences investor mood, in this paper we explore whether terrorism exerts a significant negative impact on daily stock market returns in a sample of 22 countries. The employed empirical specifications are based on flexible versions of the World CAPM, allowing for autoregressive conditional heteroscedasticity. The results suggest that terrorist activity leads to significantly lower returns on the day a terrorist attack occurs. In addition, the negative effect of terrorist activity is substantially amplified as the level of psychosocial effects increases. On the one hand, this evidence sheds light on the underlying mechanism via which terrorism affects stock markets while on the other hand, it provides further empirical support for the sentiment effect.

Prompt: Build and evaluate 'Terrorism activity, investor sentiment, and stock returns' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
