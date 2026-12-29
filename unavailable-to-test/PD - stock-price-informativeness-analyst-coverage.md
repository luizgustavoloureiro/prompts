# PD - stock-price-informativeness-analyst-coverage (2013)

Paper: https://doi.org/10.1002/cjas.1253

Paper claim (abstract/summary, unproven until replicated): We examine whether more analyst coverage translates into more informative stock prices and apply this to both developed and emerging markets. We measure price informativeness using the association between current stock returns and future earnings. We argue that more informative stock prices contain more information about future earnings. Results indicate that analysts' activities do not contribute to the impounding of future earnings information into current stock prices, in accordance with the view that analysts are outsiders who do not have full access to firm‐level information. We also find that analysts specialize according to industry and that “industry expertise” is limited to developed countries. Overall, our evidence is consistent with the explanation that analysts focus on gathering and mapping industry‐ and market‐level information (macroeconomic information) into stock prices.

Prompt: Build and evaluate 'Stock price informativeness and analyst coverage' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
