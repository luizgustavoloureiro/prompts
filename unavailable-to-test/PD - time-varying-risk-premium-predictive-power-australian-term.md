# PD - time-varying-risk-premium-predictive-power-australian-term (1995)

Paper: https://doi.org/10.1111/j.1467-629x.1995.tb00287.x

Paper claim (abstract/summary, unproven until replicated): Using weekly data on bank accepted bills over the 1976 to 1993 period, this paper provides direct evidence of the presence of a term premium in the Australian term structure. The term premium is shown to vary over time and have an adverse effect on the predictive power of the term structure. The variance of the expected term premium is quantified in terms of its lower bound relative to the upper bound of the variance of the rational expectations error. This ratio is observed to vary over sample sub periods and rise to a high of one in some periods which include the period immediately prior to the market crash.

Prompt: Build and evaluate 'TIME VARYING RISK PREMIUM AND THE PREDICTIVE POWER OF THE AUSTRALIAN TERM STRUCTURE OF INTEREST RATES' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
