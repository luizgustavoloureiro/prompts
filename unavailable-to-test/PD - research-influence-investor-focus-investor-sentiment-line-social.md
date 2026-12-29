# PD - research-influence-investor-focus-investor-sentiment-line-social (2022)

Paper: https://doi.org/10.32629/memf.v3i2.776

Paper claim (abstract/summary, unproven until replicated): The present investor sentiment detection relies mainly on the data from security exchange market, such as the discount of closed-end fund, the premium rate on the first day of IPO and other indexes. Although they can directly substitute for investor sentiment, those indexes lack objectivity and timeliness, and thus cannot provide precise evaluation over investor sentiment. With the development of information technology, people gradually engage in recreational activities and make friends via the Internet, and express their own opinions based on the on-line information. In this regard, the influence from investor focus and investor sentiment in the on-line social media upon stock market has been explored from the perspective of big data on line. According to analysis on investor sentiment and dynamics concerning stock market earnings, those two indexes are positively correlated and the sto

Prompt: Build and evaluate 'Research on Influence from Investor Focus and Investor Sentiment in On-line Social Media upon Stock Market' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
