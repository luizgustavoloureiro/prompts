# PD - securitization-risktaking-option-change-strategy (2014)

Paper: https://doi.org/10.1111/1540-6229.12040

Paper claim (abstract/summary, unproven until replicated): This article models the riskiness of structured securitization deals. The deals are put together by “banks,” which can exercise strategic options over the risk put into the deals. The banks face a trade‐off between the benefits of risk‐taking now and future franchise benefits if the deal pays off. The key insight is a convex relationship between the value of the bank's equity position and the risk in the deal. Although there is a continuum of possible risk, banks choose either the highest or lowest levels of risk open to them. Changes in strategy are discontinuous and unpredictable; a history of low risk‐taking may be a prelude to increased risk‐taking later. Competition, to the extent of reducing franchise value, can lead to more risk‐taking, as can more information in the market. The model provides insights into the risk‐taking that led up to the Great Recession and to institutions tha

Prompt: Build and evaluate 'Securitization, Risk‐Taking and the Option to Change Strategy' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
