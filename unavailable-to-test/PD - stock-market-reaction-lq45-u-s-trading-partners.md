# PD - stock-market-reaction-lq45-u-s-trading-partners (2026)

Paper: https://doi.org/10.59261/bustechno.v7i3.710

Paper claim (abstract/summary, unproven until replicated): Background: The reciprocal tariff policy introduced by President Donald J. Trump on April 2, 2025, triggered widespread uncertainty across global financial markets, with notable implications for Indonesia’s equity market. International trade measures of this nature can reshape investor sentiment, particularly among firms with substantial commercial ties to the United States. Objective: This research investigates how Indonesian equity market participants responded to the 2025 U.S. reciprocal tariff announcement by comparing average abnormal returns across pre- and post-event periods and examining market behavior surrounding the announcement date. Methods: Employing a quantitative event study design, this research selects LQ45 constituents engaged in U.S. trade activities through purposive sampling. The market-adjusted model is used as the benchmark for estimating expected returns, and the

Prompt: Build and evaluate 'Stock Market Reaction of LQ45 U.S.-Trading Partners' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
