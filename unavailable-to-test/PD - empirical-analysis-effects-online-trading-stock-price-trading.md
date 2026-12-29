# PD - empirical-analysis-effects-online-trading-stock-price-trading (2003)

Paper: https://doi.org/10.1506/n2xd-tf8y-jt4l-l6v0

Paper claim (abstract/summary, unproven until replicated): This study provides evidence regarding the effects of online trading on stock price and trading volume reactions to quarterly earnings announcements. We test for differences in stock price and volume reactions to quarterly earnings announcements between a period with a significant amount of online trading (1996‐99) and a period without online trading (1992‐95). We conjecture that online trading has increased the proportion of naive investors in the market. We predict that this will result in (1) a decrease in the average precision of investor information prior to earnings announcements leading to higher earnings response coefficients (ERCs), (2) an increase in differential interpretation of earnings leading to higher trading volume reactions that are unrelated to price change, and (3) a decrease in differential prior precision leading to a decrease in the association between trading volu

Prompt: Build and evaluate 'An Empirical Analysis of the Effects of Online Trading on Stock Price and Trading Volume Reactions to Earnings Announcements*' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
