# PD - psychology-cryptocurrency-trading-risk-protective-factors (2021)

Paper: https://doi.org/10.1556/2006.2021.00037

Paper claim (abstract/summary, unproven until replicated): Background and aims Crypto-currency trading is a rapidly growing form of behaviour characterised by investing in highly volatile digital assets based largely on blockchain technology. In this paper, we review the particular structural characteristics of this activity and its potential to give rise to excessive or harmful behaviour including over-spending and compulsive checking. We note that there are some similarities between online sports betting and day trading, but also several important differences. These include the continuous 24-hour availability of trading, the global nature of the market, and the strong role of social media, social influence and non-balance sheet related events as determinants of price movements. Methods We review the specific psychological mechanisms that we propose to be particular risk factors for excessive crypto trading, including: over-estimations of the r

Prompt: Build and evaluate 'The psychology of cryptocurrency trading: Risk and protective factors' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
