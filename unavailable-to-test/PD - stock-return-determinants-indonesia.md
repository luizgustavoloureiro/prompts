# PD - stock-return-determinants-indonesia (2021)

Paper: https://doi.org/10.32400/iaj.32196

Paper claim (abstract/summary, unproven until replicated): The purpose of this study is to provide empirical evidence regarding the effect of capital structure, company, size, earnings quality on stock returns with stock liquidity as an intervening variable. The method used in this study is descriptive and verification methods. This study uses 17 listed firms in Indonesia Stock Exchange as the sample specifically for the textile and garment industry over the period of 2014 to 2018 and analyzed by path analysis. The results show that capital structure, firm size, and earnings quality have significant and positive effects directly on stock returns and indirectly through stock liquidity. These findings imply that capital structure, firm size, earnings quality, and stock liquidity shall form positive information to investors under condition high trust of investors as the impact of decreasing asymmetric information. Consistent with signaling theory, 

Prompt: Build and evaluate 'Stock return determinants in Indonesia' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
