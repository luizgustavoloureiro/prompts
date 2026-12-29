# PD - pricing-hedging-american-fixedincome-derivatives-implied-volatility-st (2002)

Paper: https://doi.org/10.1002/fut.10031

Paper claim (abstract/summary, unproven until replicated): Most previous empirical studies using the Heath–Jarrow–Morton model (hereafter referred to as the HJM model) have focused on the one‐factor model. In contrast, this study implements the Das ( 1999 ) two‐factor Poisson–Gaussian version of the HJM model that incorporates a jump component as the second‐state variable. This study aims at examining the performance of the two‐factor model through comparing it with the one‐factor model in pricing and hedging the Eurodollar futures option. The degree of impact arising from the jump factor also is examined. In addition, three new volatility specifications are constructed to enhance further the pricing performance of the model. Their performances are compared according to three performance yardsticks—in‐sample fitting, out‐of‐sample pricing, and the hedging test. The result indicates that the two‐factor model outperforms the one‐factor model in bo

Prompt: Build and evaluate 'Pricing and hedging American fixed‐income derivatives with implied volatility structures in the two‐factor Heath–Jarrow–Morton model' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
