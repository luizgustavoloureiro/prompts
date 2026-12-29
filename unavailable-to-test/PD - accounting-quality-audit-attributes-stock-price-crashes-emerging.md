# PD - accounting-quality-audit-attributes-stock-price-crashes-emerging (2022)

Paper: https://doi.org/10.3390/risks10100195

Paper claim (abstract/summary, unproven until replicated): This study addresses the relationship between accounting quality and audit attributes (i.e., audit quality, auditor industry specialization, audit concentration, and audit fees) with companies’ SPCRs listed on the Iraqi Stock Exchange. A multivariate regression model was used to test the hypotheses. The research hypotheses were tested using a sample of 210 observations of the listed Iraqi firms from 2013 to 2018 and a multiple regression model based on the random-effects model’s panel data technique. The findings indicate a negative and significant relationship between the accounting quality, audit, auditor industry specialization and SPCRs. Results also conveyed a meaningful and positive association between stock price crash risk (SPCR) and audit fees. The results did not confirm the relationship between corporate governance and audit concentration with SPCR. The primary research model 

Prompt: Build and evaluate 'Accounting Quality and Audit Attributes on the Stock Price Crashes in an Emerging Market' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
