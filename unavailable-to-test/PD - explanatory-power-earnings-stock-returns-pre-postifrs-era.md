# PD - explanatory-power-earnings-stock-returns-pre-postifrs-era (2013)

Paper: https://doi.org/10.1108/mf-01-2010-0007

Paper claim (abstract/summary, unproven until replicated): Purpose This study aims to examine the effects of the introduction of the International Financial Reporting Standards (IFRS) on the explanatory power of earnings for stock returns in Greece. Design/methodology/approach The study uses variants of the Easton and Harris model. Moreover, the study controls for asymmetries in the information content of earnings and losses. Findings The findings show that the IFRS had several effects on the value relevance of earnings. In particular, the available information content of both earnings and earning changes decreased after the introduction of the IFRS. The reduction in the information content of earnings for returns (or the information content of book values of equity for stock prices) could be attributed to the IFRS and, in particular, to the introduction of the fair value principle. Moreover, even after controlling for the existence of asymmetri

Prompt: Build and evaluate 'The explanatory power of earnings for stock returns in the pre‐ and post‐IFRS era' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
