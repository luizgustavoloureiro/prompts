# PD - social-psychological-approach-stock-market (1966)

Paper: https://doi.org/10.1111/j.1467-6435.1966.tb02506.x

Paper claim (abstract/summary, unproven until replicated): SUMMARY Social psychological factors affecting prices on markets are of two orders: The non‐economic but objective influences, such as propaganda, rumors, incorrect news, etc. which affect the individual buyer or seller; the ‘subjective’ definition of the situation with which the individual integrates all the relevant ‘information’ and which provides him motivation for his actions. These are analyzed and exemplified in this paper, based on informal interviews with persons participating in two American exchanges and on the published literature. The setting of the brokers’ offices and of the ‘floor’ of the exchange is also considered as a source of social psychological influences on the market participants. Special consideration is given to booms and panics.

Prompt: Build and evaluate 'A SOCIAL PSYCHOLOGICAL APPROACH TO THE STOCK MARKET' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
