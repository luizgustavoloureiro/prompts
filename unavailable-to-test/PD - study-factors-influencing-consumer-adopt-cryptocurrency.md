# PD - study-factors-influencing-consumer-adopt-cryptocurrency (2023)

Paper: https://doi.org/10.5296/bms.v14i2.21074

Paper claim (abstract/summary, unproven until replicated): Cryptocurrencies have become one of the most traded financial assets in the last decade. The first half of 2022 will not be easily forgotten by the crypto faithful as it shifted investor sentiment after a monster cryptocurrency rally in 2021 that saw bitcoin (BTC) and altcoins scale multiple record peaks. Just as users were getting comfortable with their passive DeFi incomes, Terra and its non-collaterised stablecoin collapsed in a sensational turn of events. Three Arrows Capital (3AC), a crypto hedge fund that managed assets worth about $10bn at its peak, went bankrupt as falling crypto prices forced liquidations of collateralized loans and leveraged trading positions across the industry, aggravating the sell-off. Investor sentiment plummeted as crypto lending platforms like Celsius and Babel suspended withdrawals for clients. Investor sentiment plummeted as crypto lending platforms lik

Prompt: Build and evaluate 'Study of Factors Influencing Consumer to Adopt Cryptocurrency' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
