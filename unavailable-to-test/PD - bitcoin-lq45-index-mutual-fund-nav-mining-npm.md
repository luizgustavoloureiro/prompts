# PD - bitcoin-lq45-index-mutual-fund-nav-mining-npm (2025)

Paper: https://doi.org/10.70062/globaleconomics.v2i4.405

Paper claim (abstract/summary, unproven until replicated): This study analyzes the effect of Bitcoin prices, the LQ45 Index, mutual fund net asset value (NAV), and the net profit margin (NPM) of gold mining companies on the price of gold as a safe haven asset within the context of the Indonesian financial market. Gold is often seen as a safe haven asset that is the primary choice of investors when economic uncertainty increases, but the relationship between gold and various other investment instruments still requires further study. This study uses a multiple linear regression method with a robust standard errors approach to analyze 420 monthly and quarterly data observations during the 2018-2022 period. The results of the study found that the price of Bitcoin and the NPM of gold mining companies had a significant positive influence on the price of gold, while the LQ45 Index had a significant influence effect. Meanwhile, the NAV of mutual funds s

Prompt: Build and evaluate 'Bitcoin, LQ45 Index, Mutual Fund NAV, and Mining NPM Impact on Gold as Safe Haven' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
