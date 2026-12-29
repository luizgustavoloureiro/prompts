# PD - nexus-between-investor-sentiment-equity-returns-pakistan-stock (2023)

Paper: https://doi.org/10.32350/aar.22.02

Paper claim (abstract/summary, unproven until replicated): The term Investor Sentiment (IS) depicts the mental activities of investors and reflects their expectations towards the market. It plays a crucial role in their decision making process, which ultimately affects the stock market. The current research attempted to examine the nexus between IS and Equity Returns (ER) of 61 financial and non-financial firms of the KSE-100 index of Pakistan Stock Exchange (PSX). Data was collected from the official website of PSX and the published annual reports of the companies for the period 2008–2019. Vector Auto Regression Model (VAR) was used to determine the relationship between dependent and independent variables. The findings revealed that the Share Turnover (SHT) and Money Flow Index (MFI) indicated a significant positive relationship with ER for the KSE-100 index. Similarly, the Price Earnings Ratio (PER) was found to be significantly inversely rela

Prompt: Build and evaluate 'Nexus between Investor Sentiment and Equity Returns in Pakistan Stock Exchange' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
