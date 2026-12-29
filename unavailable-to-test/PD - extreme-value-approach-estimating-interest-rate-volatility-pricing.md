# PD - extreme-value-approach-estimating-interest-rate-volatility-pricing (2007)

Paper: https://doi.org/10.1287/mnsc.1060.0628

Paper claim (abstract/summary, unproven until replicated): This paper proposes an extreme value approach to estimating interest-rate volatility, and shows that during the extreme movements of the U.S. Treasury market the volatility of interest-rate changes is underestimated by the standard approach that uses the thin-tailed normal distribution. The empirical results indicate that (1) the volatility of maximal and minimal changes in interest rates declines as time-to-maturity rises, yielding a downward-sloping volatility curve for the extremes; (2) the minimal changes are more volatile than the maximal changes for all data sets and for all asymptotic distributions used; (3) the minimal changes in Treasury yields have fatter tails than the maximal changes; and (4) for both the maxima and minima, the extreme changes in short-term rates have thicker tails than the extreme changes in long-term rates. This paper extends the standard option-pricing mod

Prompt: Build and evaluate 'An Extreme Value Approach to Estimating Interest-Rate Volatility: Pricing Implications for Interest-Rate Options' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
