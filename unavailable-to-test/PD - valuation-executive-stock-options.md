# PD - valuation-executive-stock-options (1995)

Paper: https://doi.org/10.1108/eb018536

Paper claim (abstract/summary, unproven until replicated): The executive stock option (ESO) valuation model developed in this research amends the popular exchange traded option pricing models such as Black and Scholes (1973), Whaley (1981), and Cox, Ross, and Rubinstein (1979) to include economic features of the ESO contract that previously have been ignored. One of these features is the non‐transferability of the ESO, which creates a situation where the ESO might be exercised when an otherwise identical exchange traded option would not. Another feature is the hybrid nature of the ESO; it is not solely either an American option or a European option. The results of the comparative statics indicate that the impact of the non‐transferability of the ESO value is significant, whereas the hybrid feature of the ESO results in values that are very similar to American option values. The economic implication is that if an American or European option model

Prompt: Build and evaluate 'Valuation of Executive Stock Options' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
