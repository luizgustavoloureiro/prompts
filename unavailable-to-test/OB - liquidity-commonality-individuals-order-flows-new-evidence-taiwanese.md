# OB - liquidity-commonality-individuals-order-flows-new-evidence-taiwanese (2016)

Paper: https://doi.org/10.1111/ajfs.12141

Paper claim (abstract/summary, unproven until replicated): By using data that distinguish order flow among types of trader, we provide new evidence that retail investors’ trading leads to strong liquidity commonality in the Taiwanese stock market. The liquidity provision of retail traders is cross‐sectionally correlated with each other and comoves closely with the market‐wide liquidity. Order flows of foreign and domestic institutional traders, despite co‐moving within their order flows, contribute substantially less to the market‐wide commonality. Commonality is stronger for large and index‐included stocks. The size effect and index inclusion effect are found for retailers’ order flows but not with institutional liquidity provision. Our results suggest that herd trading among retail investors can drive liquidity commonality in markets with active individual participants.

Prompt: Build and evaluate 'Liquidity Commonality in Individuals’ Order Flows: New Evidence from the Taiwanese Stock Market' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
