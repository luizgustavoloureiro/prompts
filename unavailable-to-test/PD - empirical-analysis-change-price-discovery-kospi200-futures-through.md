# PD - empirical-analysis-change-price-discovery-kospi200-futures-through (2006)

Paper: https://doi.org/10.1108/jdqs-02-2006-b0003

Paper claim (abstract/summary, unproven until replicated): This paper estimates the contribution of KOSPI200 futures to spot price discovery based on methodology of ‘information share’, which is suggested by Hasbrouck (1995). Using the intraday data covering sample period from year 1997 to 2003, I estimate information share with specification of Vector Error Correction Model. Main empirical findings are summarized as followings; First. estimate of information share is above 60 percent on average through-out the entire sample period. Second. the contribution of KOSPI200 futures to error correction increased during the recent year of sample period. showing that futures price have strong tendency to lead the spot price. Third. price discovery of KOSPI200 futures have significantly positive relationship with program trading volume and seems to increase under contango. These empirical findings explain the ‘market maturity effect’ that role of futures

Prompt: Build and evaluate 'An Empirical Analysis on Change in Price Discovery of KOSPI200 Futures Through Market Maturity Process' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
