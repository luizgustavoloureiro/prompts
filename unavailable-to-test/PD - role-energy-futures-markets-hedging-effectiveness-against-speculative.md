# PD - role-energy-futures-markets-hedging-effectiveness-against-speculative (2009)

Paper: https://doi.org/10.58886/jfi.v7i1.2573

Paper claim (abstract/summary, unproven until replicated): When crude oil price was skyrocketing toward 150 dollars per barrel in 2008, commodity-market regulators began to investigate whether energy-market players were injecting false data into the marketplace to influence perceptions about energy market supply and demand. Of course, this investigation was mainly prodded by public outcry and Congress searching for villains of the day. One aspect of the concerns of the regulators was that companies might be reporting inventory levels that were inaccurate to benefit their own trading positions. For example, a company could theoretically underreport barrels in their tanks at a key hub to suggest oil was scarcer than it really was, and then sold its physical oil at a premium when oil prices jump on misleading news. Another concern was whether companies conduct some physical oil sales and purchases solely to influence short-term pricing on energy ma

Prompt: Build and evaluate 'Role of Energy Futures Markets: Hedging Effectiveness against Speculative Forces' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
