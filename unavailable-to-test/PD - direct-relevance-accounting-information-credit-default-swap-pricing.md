# PD - direct-relevance-accounting-information-credit-default-swap-pricing (2011)

Paper: https://doi.org/10.1111/j.1468-5957.2011.02264.x

Paper claim (abstract/summary, unproven until replicated): This paper examines the direct relevance of accounting information for credit default swap (CDS) pricing. Prior research on the impact of accounting information for CDS pricing has neglected to include either the output of theoretical CDS pricing models or credit ratings, both of which should impound credit relevant accounting information. Both in‐ and out‐of‐sample testing results suggest that accounting information's explanatory power for CDS prices is significantly diminished when this additional information is included in regression models. Empirical findings suggest a larger indirect role for accounting information in pricing CDS’, which play an important role in credit risk price discovery.

Prompt: Build and evaluate 'The Direct Relevance of Accounting Information for Credit Default Swap Pricing' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
