# PD - credit-rating-announcement-bond-liquidity-case-emerging-bond (2022)

Paper: https://doi.org/10.1108/jefas-08-2020-0314

Paper claim (abstract/summary, unproven until replicated): Purpose This study examines the effect of the informational content of local credit rating announcements in emerging markets on the liquidity of their bond markets. This study analyses the liquidity of bonds in various emerging bond markets using a sample of nine countries: Argentina, Mexico, Peru, Hungary, Poland, Spain, Turkey, Hong Kong and Greece. The sample includes daily data on sovereign bonds that go from July 2009 to July 2017. The main focus is on the period before and after the sovereign debt crisis. This study notes that the bond liquidity is affected due to the sign of the rating granted by the rating agencies for each country. Design/methodology/approach This study aims to question the sources of liquidity problem of sovereign bonds issued by the emerging countries. The study’s database consists of daily data of all nine emerging countries for the period from July 2009 to J

Prompt: Build and evaluate 'Credit rating announcement and bond liquidity: the case of emerging bond markets' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
