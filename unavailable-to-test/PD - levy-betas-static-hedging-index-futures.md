# PD - levy-betas-static-hedging-index-futures (2011)

Paper: https://doi.org/10.1002/fut.20548

Paper claim (abstract/summary, unproven until replicated): This study considers calibration to forward‐looking betas by extracting information on equity and index options from prices using Lévy models. The resulting calibrated betas are called Lévy betas. The objective of the proposed approach is to capture market expectations for future betas through option prices, as betas estimated from historical data may fail to reflect structural change in the market. By assuming a continuous‐time capital asset pricing model (CAPM) with Lévy processes, we derive an analytical solution to index and stock options, thus permitting the betas to be implied from observed option prices. One application of Lévy betas is to construct a static hedging strategy using index futures. Employing Hong Kong equity and index option data from September 16, 2008 to October 15, 2009, we show empirically that the Lévy betas during the sub‐prime mortgage crisis period were much 

Prompt: Build and evaluate 'Lévy betas: Static hedging with index futures' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
