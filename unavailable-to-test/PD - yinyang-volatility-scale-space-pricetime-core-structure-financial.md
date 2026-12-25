# PD - yinyang-volatility-scale-space-pricetime-core-structure-financial (2012)

Paper: https://doi.org/10.1108/20441391211252157

Paper claim (abstract/summary, unproven until replicated): Purpose The purpose of this study is to discover and model the asymmetry in the price volatility of financial markets, in particular the foreign exchange markets as the first underlying applications. Design/methodology/approach The volatility of the financial market price is usually defined with the standard deviation or variance of the price or price returns. This standard definition of volatility is split into the upper part and the lower one, which are termed here as Yang volatility and Yin volatility. However, the definition of yin‐yang volatility depends on the scale of the time, thus the notion of scale space of price‐time is also introduced. Findings It turns out that the duality of yin‐yang volatility expresses not only the asymmetry of price volatility, but also the information about the trend. The yin‐yang volatilities in the scale space of price‐time provide a complete represe

Prompt: Build and evaluate 'Yin‐yang volatility in scale space of price‐time: a core structure of financial market risk' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
