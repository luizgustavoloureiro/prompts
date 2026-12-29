# PD - corporate-social-responsibility-post-earnings-announcement-drift-evide (2021)

Paper: https://doi.org/10.3390/su13116496

Paper claim (abstract/summary, unproven until replicated): To promote corporate social responsibility (CSR) in emerging markets such as South Korea to the level of developed nations, support from capital market investors is necessary. That is, CSR activities expand if capital market investors actively invest in companies that pursue such activities. This study thus analyzes the influence of the level of CSR activities on the post-earnings-announcement drift (PEAD) of publicly listed companies in South Korea, given the need to analyze the relationship between capital markets and CSR, which is part of sustainability management strategies. A sample of Korean firms listed on the Korean Stock Exchange from 2014 to 2018 was used for the regression analysis. The financial and stock return data were extracted from the KIS-Value database and CSR activities data were collected from the Korea Economic Justice Institute (KEJI) Index. The empirical analysis 

Prompt: Build and evaluate 'Corporate Social Responsibility and Post Earnings Announcement Drift: Evidence from Korea' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
