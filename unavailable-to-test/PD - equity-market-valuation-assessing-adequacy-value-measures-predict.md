# PD - equity-market-valuation-assessing-adequacy-value-measures-predict (2001)

Paper: https://doi.org/10.1177/031289620102600205

Paper claim (abstract/summary, unproven until replicated): Following the work of Lee, Myers and Swaminathan (1999), we develop robust tests of their intrinsic value measure, along with other traditional measures of value, for the Australian Stock Market. Specifically, we apply the tests to a broadly matched version of the Australian Asia Pacific Extra Liquid Series (APELS), which was recently introduced to Australia. A primary motivation for the paper was to assess the suggestion implied in the US study of a violation of capital market efficiency, where the use of publicly available information, namely a fundamental valuation measure using consensus analysts forecasts, could be used to predict returns. Our results do not support the conclusions reached by Lee, Myers and Swaminathan (1999). Possible reasons for this are the differing Market structures, the use of a different Index or the use of alternative statistical tests.

Prompt: Build and evaluate 'Equity Market Valuation: Assessing the Adequacy of Value Measures to Predict Index Returns' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
