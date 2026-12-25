# PD - liquidity-price-informativeness-options-evidence-extended-trading-hour (2025)

Paper: https://doi.org/10.1002/fut.70026

Paper claim (abstract/summary, unproven until replicated): This paper explores the trading dynamics of the options market during extended trading hours (ETHs). During ETH, the options market is characterized by low liquidity and decreased trading activities, yet there is an increased likelihood of informed trading. The introduction of ETH improves overall market liquidity on the following trading day, as reflected by a reduction in the quoted and effective bid–ask spreads, for both index options and their underlying constituents. The improvement of liquidity is due to the timely incorporation of overnight news into option prices during ETH. Moreover, option prices during ETH are informative for the index level and realized volatility in the subsequent regular trading hours.

Prompt: Build and evaluate 'Liquidity and Price Informativeness of Options: Evidence From Extended Trading Hours' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
