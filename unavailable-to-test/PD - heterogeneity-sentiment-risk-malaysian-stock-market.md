# PD - heterogeneity-sentiment-risk-malaysian-stock-market (2016)

Paper: https://doi.org/10.33736/uraf.292.2016

Paper claim (abstract/summary, unproven until replicated): Behavioral risks including investor sentiment plays an important roles in Asia’s stock market behaviors but theoretically and empirically not well understood in traditional conditional means statistic partly due to its heterogeneity roles. In contrast to the existing studies, this paper examine the heterogeneity roles of investor sentiment proxies (i.e. CSI, BCS, and FKLI) in influencing various aggregate stock market indices in Malaysia. The proposed sentiment proxies relation to stock returns are statistically analyzed using mean-based (OLS) and quantile based (QR) regression methods to uncover the relationships accross full range of stock market returns conditional distributions. In the analysis, we examine the possible multidimensional association of various conditional of sentiments (i.e. average, sentiment states, market states, and interaction between sentiment and market states) 

Prompt: Build and evaluate 'HETEROGENEITY OF SENTIMENT RISK IN MALAYSIAN STOCK MARKET' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
