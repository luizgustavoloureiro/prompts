# PD - option-pricing-theory-asset-expectations-review-discussion-tribute (1986)

Paper: https://doi.org/10.1111/j.1540-6288.1986.tb01133.x

Paper claim (abstract/summary, unproven until replicated): James Boness shared with other early option theorists the hope that options could be used to infer investor expectations revealed in observed market prices. His research unfortunately pre‐dated theoretical tools that might have helped that hope become a reality. Moreover, the modern option theory of Black and Scholes, Merton, Rubinstein, and others appeared to have “doomed to failure” any attempt to pursue the original “expectations intuition,” since expectations terms are not explicit terms in their option pricing equations. A subsequent theoretical advance by O'Brien, following Brennan, along with some observations by Figlewski, have furthered the possibility that obtaining implied expectations from observed option prices can become a reality. This review discussion of the literature is in honor of James Boness. The review is confined to the fundamental theory of valuing dividend‐prote

Prompt: Build and evaluate 'OPTION PRICING THEORY AND ASSET EXPECTATIONS: A Review and Discussion in Tribute to James Boness' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
