# PD - expectations-hypothesis-term-structure-eurocurrency-markets (1994)

Paper: https://doi.org/10.1111/j.1468-5957.1994.tb00317.x

Paper claim (abstract/summary, unproven until replicated): This paper uses daily eurocurrency deposit rates for six currencies to extend previous research on the expectations hypothesis of the term structure. The reported results confirm earlier findings that the behavior of long term interest rates is perverse. For example, it is shown that in the case of five‐year eurocurrency deposits denominated in US dollars, German marks and Swiss francs, the coefficient relating the excess holding period return to the yield spread between long and short term securities exceeds one, implying that long term rates tend to move in a direction opposite to the prediction of the expectations hypothesis. This study also employs a variety of techniques to examine the temporal stability of the coefficient in both the long and short maturity regressions used in testing the expectations hypothesis. While we do find instability, the nature of the parameter variation i

Prompt: Build and evaluate 'THE EXPECTATIONS HYPOTHESIS OF THE TERM STRUCTURE IN EUROCURRENCY MARKETS' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
