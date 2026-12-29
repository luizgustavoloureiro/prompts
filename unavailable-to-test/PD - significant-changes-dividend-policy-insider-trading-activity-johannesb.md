# PD - significant-changes-dividend-policy-insider-trading-activity-johannesb (1991)

Paper: https://doi.org/10.4102/sajbm.v22i4.901

Paper claim (abstract/summary, unproven until replicated): The objective with this article was to determine whether insider trading related to unannounced dividend policy changes provided abnormal returns for shares listed on the Johannesburg Stock Exchange (JSE). The results indicate that insiders as a group seem to exhibit 'remarkable timing ability'. Significant changes in insider trading activity were detected during the six-month period prior to the resumption (omission) announcement. Company insiders trading prior to dividend changes announcements earned consistently large positive abnormal returns (avoid large negative abnormal returns). It is recommended that company insiders be required to make public the market positions they take in their company's shares. This can be expected to reduce the abnormal returns derived from insider trading and will also contribute towards improving the efficiency of the JSE.

Prompt: Build and evaluate 'Significant changes in dividend policy and insider trading activity on the Johannesburg Stock Exchange' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
