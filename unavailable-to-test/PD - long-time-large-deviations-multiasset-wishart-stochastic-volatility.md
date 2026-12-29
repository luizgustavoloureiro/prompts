# PD - long-time-large-deviations-multiasset-wishart-stochastic-volatility (2019)

Paper: https://doi.org/10.1137/18m1197588

Paper claim (abstract/summary, unproven until replicated): In this paper, we prove a large deviations principle for the class of multidimensional affine stochastic volatility models considered in [C. Gourieroux and R. Sufana (2010), J. Bus. Econom. Statist., 28, pp. 438--451], where the volatility matrix is modeled by a Wishart process. This class extends the very popular Heston model to the multivariate setting, thus allowing us to model the joint behavior of a basket of stocks or several exchange rates. We then use the large deviations principle to obtain an asymptotic approximation for the implied volatilities of various options and to develop an asymptotically optimal importance sampling algorithm, to reduce the number of simulations when using Monte Carlo methods for price derivatives. The theory is illustrated with foreign exchange option pricing examples.

Prompt: Build and evaluate 'Long-Time Large Deviations for the Multiasset Wishart Stochastic Volatility Model and Option Pricing' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
