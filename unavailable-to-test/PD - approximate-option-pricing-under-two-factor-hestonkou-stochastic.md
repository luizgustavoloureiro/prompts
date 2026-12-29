# PD - approximate-option-pricing-under-two-factor-hestonkou-stochastic (2023)

Paper: https://doi.org/10.1007/s10287-023-00486-8

Paper claim (abstract/summary, unproven until replicated): Under a two-factor stochastic volatility jump (2FSVJ) model we obtain an exact decomposition formula for a plain vanilla option price and a second-order approximation of this formula, using Itô calculus techniques. The 2FSVJ model is a generalization of several models described in the literature such as Heston (Rev Financ Stud 6(2):327–343, 1993); Bates (Rev Financ Stud 9(1):69–107, 1996); Kou (Manag Sci 48(8):1086–1101, 2002); Christoffersen et al. (Manag Sci 55(12):1914–1932, 2009) models. Thus, the aim of this study is to extend some approximate pricing formulas described in the literature, like formulas in Alòs (Finance Stoch 16(3):403–422, 2012); Merino et al. (Int J Theor Appl Finance 21(08):1850052, 2018); Gulisashvili et al. (J Comput Finance 24(1), 2020), to pricing under the more general 2FSVJ model. Moreover, we provide numerical illustrations of our pricing method and its acc

Prompt: Build and evaluate 'Approximate option pricing under a two-factor Heston–Kou stochastic volatility model' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
