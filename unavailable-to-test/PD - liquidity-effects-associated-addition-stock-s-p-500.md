# PD - liquidity-effects-associated-addition-stock-s-p-500 (1998)

Paper: https://doi.org/10.1111/j.1540-6288.1998.tb01612.x

Paper claim (abstract/summary, unproven until replicated): This study examines changes in stock liquidity, as measured by the bid/ask spread, when a stock is added to the S&P 500 Index. The paper presents evidence of a significant decrease in the bid/ask spread upon S&P 500 addition, however, this effect is limited to only those stocks that were not trading listed options. Further, the decrease in the bid/ask spread for nonoptioned stocks is accompanied by a significant and permanent increase in share price and trading volume. While optioned stocks experience a permanent increase in trading volume, they experience only a temporary increase in share price. The findings for optioned stocks support the hypothesis that the price and volume effects associated with S&P 500 addition derive from temporary price pressure. Findings pertaining to the nonoptioned stocks indicate that the price and volume effects associated with S&P addition reflect enhanced

Prompt: Build and evaluate 'The liquidity effects associated with addition of a stock to the S&P 500 index: evidence from bid/ask spreads' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
