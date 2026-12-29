# PD - does-ifrs-convergence-affect-earnings-quality-market-volatility (2022)

Paper: https://doi.org/10.22495/cbsrv3i1art7

Paper claim (abstract/summary, unproven until replicated): In 2006, Egypt issued new standards to be in line with the International Financial Reporting Standards (IFRS). The new Egyptian Accounting Standards (EAS) were created with the intention of making financial statements more comparable and transparent, and they replaced the country’s previous 1997 and 2002 standards. This study aims to investigate how these new modifications of the EAS affect the market volatility (MV) and earnings quality (EQ) in such a developing country. Using data from 184 observations from 46 non-financial Egyptian listed firms for the period from 2013 to 2018, our results show that IFRS convergence has no effect on EQ (Mahmoud, 2018; Osinubi, 2020). Earnings quality is also found to be inversely related to MV (Hung & Van, 2020; Wongchoti, Tian, Hao, Ding, & Zhou, 2021), and IFRS has a significant positive impact on MV. The results also confirm no change in EQ and MV 

Prompt: Build and evaluate 'Does IFRS convergence affect earnings quality and market volatility?' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
