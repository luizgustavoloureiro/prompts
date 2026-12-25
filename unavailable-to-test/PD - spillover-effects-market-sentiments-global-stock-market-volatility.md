# PD - spillover-effects-market-sentiments-global-stock-market-volatility (2024)

Paper: https://doi.org/10.3390/jrfm17120569

Paper claim (abstract/summary, unproven until replicated): In behavioral economics, it has widely been documented that there might be a close relationship between overall market sentiment and economic performance, such as GDP per capita. In this paper, we investigate the effects of market sentiment on stock market volatility, which has widely been recognized as an important factor for economic sustainability. In particular, we aim to identify the existence of spillover effects of market sentiments on global stock market volatility. As a first attempt, we chose ten countries from major economic regions over the world (including America, Asia, Europe, and Oceania), and analyzed their interdependence and interconnectedness using a GJR-GARCH-MIDAS model. The results highlight that an individual country’s stock market volatility is significantly influenced not only by its own market sentiment (proxied by the consumer confidence index) but also by the

Prompt: Build and evaluate 'The Spillover Effects of Market Sentiments on Global Stock Market Volatility: A Multi-Country GJR-GARCH-MIDAS Approach' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
