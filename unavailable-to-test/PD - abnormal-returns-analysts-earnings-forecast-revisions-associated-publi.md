# PD - abnormal-returns-analysts-earnings-forecast-revisions-associated-publi (1995)

Paper: https://doi.org/10.1111/j.1475-6803.1995.tb00578.x

Paper claim (abstract/summary, unproven until replicated): We examine the reaction of stocks and the response of financial analysts' earnings forecasts to securities recommended as “Stock Highlights” by Value Line Investment Survey. Significant abnormal returns appear around the publication of stock highlights. Stock price responses are relatively efficient and permanent. Using earnings expectation data provided by the Institutional Brokers Estimate System, we find analysts raise their forecasts significantly following Value Line recommendations. Near‐term forecast revisions are significantly related to stock returns at the time of the recommendations. Thus, an explanation for Value Line's security recommendation success is its ability to generate firm‐specific earnings information.

Prompt: Build and evaluate 'ABNORMAL RETURNS AND ANALYSTS' EARNINGS FORECAST REVISIONS ASSOCIATED WITH THE PUBLICATION OF “STOCK HIGHLIGHTS” BY VALUE LINE INVESTMENT SURVEY' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
