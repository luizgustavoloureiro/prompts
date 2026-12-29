# PD - canonical-distribution-implied-binomial-tree-pricing-american-options (2011)

Paper: https://doi.org/10.1002/fut.20555

Paper claim (abstract/summary, unproven until replicated): In this study, a new approach to pricing American options is proposed and termed the canonical implied binomial (CIB) tree method. CIB takes advantage of both canonical valuation (Stutzer, 1996) and the implied binomial tree method (Rubinstein, 1994). Using simulated returns from geometric Brownian motions (GBM), CIB produced very similar prices for calls and European puts as those of Black–Scholes (BS). Applied to a set of over 15,000 American‐style S&P 100 Index puts, CIB outperformed BS with historic volatility in pricing out‐of‐the‐money options; in addition, it outperformed the canonical least‐squares Monte Carlo (Liu, 2010) in the dynamic hedging of in‐the‐money options. Furthermore, CIB suggests that regular GBM‐based Monte Carlo can be extended to American options pricing by also utilizing the implied binomial tree. © 2011 Wiley Periodicals, Inc. Jrl Fut Mark

Prompt: Build and evaluate 'Canonical Distribution, Implied Binomial Tree, and the Pricing of American Options' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
