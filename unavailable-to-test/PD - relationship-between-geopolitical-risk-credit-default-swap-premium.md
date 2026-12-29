# PD - relationship-between-geopolitical-risk-credit-default-swap-premium (2023)

Paper: https://doi.org/10.15388/ekon.2023.102.1.5

Paper claim (abstract/summary, unproven until replicated): This study investigates the relationship between the geopolitical risk in Turkey arising out of the war and terror incidents happened in the region during the period 2003:01-2020:06 with the CDS premium. A two-step approach is undertaken for this assessment, in which an ARDL limit test and then a time-varying symmetric and asymmetric causality test are applied to study the possible causality vis-a-vis the subperiods. The ARDL limit test does not reject the hypothesis that there is a co-integrated relationship between CDS premium and geopolitical risk index. In addition, the time-varying symmetric and asymmetric test also identifies causality between CDS premium and geopolitical risk, and establishes periods where the latter influences the former variable both in a positive and negative way. In summary, both the ARDL limit test and the time-varying symmetric and asymmetric test deduce a c

Prompt: Build and evaluate 'The Relationship Between Geopolitical Risk and Credit Default Swap Premium: Evidence from Turkey*' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
