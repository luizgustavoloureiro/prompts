# PD - share-market-reaction-arrival-unanticipated-information-test-uncertain (1995)

Paper: https://doi.org/10.4102/sajbm.v26i2.822

Paper claim (abstract/summary, unproven until replicated): The objective of this study is to determine whether companies listed on the Johannesburg Stock Exchange (JSE) overreacted to the arrival of unanticipated information during the period 1975-1992. In this article, a modified version of the Efficient Market Hypothesis called the Uncertain Information Hypothesis (UIH) is tested in order to explain the response of rational, risk-averse investors to news of a dramatic financial nature. The findings demonstrate that regardless of whether the news was good or bad, the average pattern of price adjustments after the initial reaction was significantly positive. Because the volatility of the share prices was also shown to rise significantly after both unanticipated good and bad news, the incremental returns to shareholders can be interpreted as compensating investors for bearing the added risk associated with uncertainty. The results provide strong 

Prompt: Build and evaluate 'The share market reaction to the arrival of unanticipated information: A test of the Uncertain Information Hypothesis to determine the efficiency of the Johannesburg Stock Exchange' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
