# PD - investor-sentiments-stock-returns-emerging-market-evidence-pakistan (2022)

Paper: https://doi.org/10.52567/pjsr.v4i04.816

Paper claim (abstract/summary, unproven until replicated): Research is being done to determine whether investor mood has a substantial influence on Pakistan's diverse industry returns. Investor sentiment research mostly focuses on the stock market, with little emphasis given to how investor sentiment affects returns in particular industries. Using Principle Component Analysis, our research work used a repetitive variable to investigate the association between investor sentiment and the equity market returns of a certain sector. Study discovers a correlation between market investor sentiment and selected industrial returns. According to the intended research, investor sentiment can be divided into two categories: optimistic and pessimistic. The findings reveal that optimistic investor sentiment positively affects equity returns in the cement, textile, and auto industries, while pessimistic investor sentiment has no impact on stock returns in the 

Prompt: Build and evaluate 'INVESTOR SENTIMENTS AND STOCK RETURNS IN EMERGING MARKET: EVIDENCE FROM PAKISTAN STOCK EXCHANGE (PSX)' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
