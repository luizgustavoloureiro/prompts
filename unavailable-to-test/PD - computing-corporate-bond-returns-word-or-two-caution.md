# PD - computing-corporate-bond-returns-word-or-two-caution (2023)

Paper: https://doi.org/10.1007/s11142-023-09777-6

Paper claim (abstract/summary, unproven until replicated): We offer several suggestions for researchers using corporate bond return data. First, despite clear instructions from older papers (e.g., Bessembinder et al., The Review of Financial Studies 22:4219–4258, 2009) about ways to compute credit excess returns, a lot of recent research simply subtracts a Treasury Bill return. We show that this imprecision is likely to contaminate inferences, as the rate component of returns is negatively correlated to the spread component. This is a problem for all research looking at corporate bond returns, especially time series analysis and safer corporate bonds (e.g., investment grade). We provide a simple approach using Wharton Research Data Services (WRDS) data to remove the interest rate component of corporate bond returns. Second, we note significant differences in the coverage of corporate bonds across the Trade Reporting and Compliance Engine (TRACE)

Prompt: Build and evaluate 'Computing corporate bond returns: a word (or two) of caution' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
