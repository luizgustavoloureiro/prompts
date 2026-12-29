# PD - effect-earnings-growth-audit-quality-investment-opportunity-set (2022)

Paper: https://doi.org/10.38142/jogta.v2i1.656

Paper claim (abstract/summary, unproven until replicated): This study aims to examine the effect of earnings growth, audit quality, and investment opportunity set on earnings quality in financial sector companies on the Indonesia Stock Exchange for the 2016-2020 period. Earning growth variable is measured by the earnings growth index, audit quality is measured by the dummy variable, the investment opportunity set is measured by MVBVA, and earnings quality is measured by QER. This type of research is a quantitative effect research using secondary data. The sampling technique used was non-probability sampling with a purposive sampling method which resulted in 34 companies as research samples from 103 companies. The data analysis technique in this study is multiple linear regression using the SPSS 26 program. The partial results show that earnings growth has a significant and positive effect on earnings quality, and audit quality and investment opp

Prompt: Build and evaluate 'The Effect of Earnings Growth, Audit Quality, Investment Opportunity Set on Earnings Quality of Financials Sector Companies on the Indonesia Stock Exchange' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
