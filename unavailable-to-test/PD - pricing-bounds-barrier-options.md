# PD - pricing-bounds-barrier-options (2013)

Paper: https://doi.org/10.1002/fut.21641

Paper claim (abstract/summary, unproven until replicated): This article proposes the optimal pricing bounds on barrier options in an environment where plain‐vanilla options and no‐touch options can be used as hedging instruments. Super‐ and sub‐hedging portfolios are derived without specifying any underlying processes, which are static ones consisting of not only plain‐vanilla options but also cash‐paying no‐touch options and/or asset paying no‐touch options that pay one cash or one underlying asset, respectively, if the barrier has not been hit. Moreover, the prices of these portfolios turn out to be the optimal pricing bounds through finding risk‐neutral measures under which the barrier option price is equal to the hedging portfolio's value. The model‐independent pricing bounds are useful because the price of a barrier option is significantly dependent on a model. It is demonstrated through numerical examples that prices outside the pricing bo

Prompt: Build and evaluate 'Pricing Bounds on Barrier Options' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
