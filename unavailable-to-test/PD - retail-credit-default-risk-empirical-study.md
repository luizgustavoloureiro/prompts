# PD - retail-credit-default-risk-empirical-study (2013)

Paper: https://doi.org/10.24297/ijmit.v3i1.4647

Paper claim (abstract/summary, unproven until replicated): This study empirically examines the role of various socio -demographic and financial factors that determine borrowers default risk in housing loans. Using the data from the housing loan accounts (sanctioned from 1999-2010) of two public sector banks in Bangalore, the study investigates the repayment pattern of two groups of borrowers: defaulters and non-defaulters and group them into different risk level. The study uses stepwise regression to find the extent of influence of socio demographic and financial factors on default risk. The outcome of the study indicates that the association of financial variables like Net worth, Income, maturity and loan size are more significant on borrower default risk. However, one cannot ignore the sociodemographic variables like age, educational level, Number of dependents and experience in the job which otherwise may inhibit lender to properly assess cre

Prompt: Build and evaluate 'Retail Credit Default Risk An Empirical Study' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
