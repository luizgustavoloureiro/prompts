# PD - stock-price-movement-around-merger-announcements-insider-trading (2014)

Paper: https://doi.org/10.1108/mf-09-2013-0256

Paper claim (abstract/summary, unproven until replicated): Purpose – The purpose of this paper is to examine the stock price movements for existence of informed trading prior to a merger announcement for the companies listed on the emerging markets of India for the period from 1996 to 2010. Design/methodology/approach – This study applies several event study methodologies and regression analyses to analyze the stock price movement surrounding a merger announcement. The paper divides mergers in two different types: industry merger cases and non-industry merger cases and in two different time periods: recession and boom. Findings – The results show that the information held only by insiders’ works its way into prices. The paper finds strong evidence of insider trading in the case of industry mergers and mergers during recessions. Practical implications – The results from this study have immediate policy implications for India and other developing 

Prompt: Build and evaluate 'Stock price movement around the merger announcements: insider trading or market anticipation?' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
