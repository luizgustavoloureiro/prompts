# PD - pricing-currency-options-scheduled-unscheduled-announcement-effects-vo (1993)

Paper: https://doi.org/10.1002/mde.4090140404

Paper claim (abstract/summary, unproven until replicated): It is well documented that exchange rate volatility is time‐varying and that it can be affected by scheduled events such as money supply announcements and unscheduled ones such as spot market interventions and interest rate changes. This study provides a European event model (E model) for currency call options that explicitly addresses the volatility effects of these two classes of events. Managers who are concerned with hedging in an environment of changing volatility may find the E model useful. The E and modified Black‐Scholes (MBS) models have similar average errors in predicting option price changes across event windows and do better than a naive no‐change prediction. The E model tends to reduce the underpricing of convex, short‐term out‐of‐the‐money options and the mispricing of most classes of convex options.

Prompt: Build and evaluate 'Pricing currency options with scheduled and unscheduled announcement effects on volatility' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
