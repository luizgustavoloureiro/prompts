# PD - bitcoin-halving-how-effective-is-it-driving-cryptocurrency (2025)

Paper: https://doi.org/10.3390/jrfm19010002

Paper claim (abstract/summary, unproven until replicated): Bitcoin halving is a quadrennial event that halves mining rewards and is believed to influence cryptocurrency prices and cryptocurrency market dynamics. This study examines the effect of Bitcoin halving on Cryptocurrency Prices, with Government Regulations, Market Sentiment, and Cryptocurrency Performance as mediating variables. A quantitative research approach was employed, gathering original data via survey instruments from 294 participants within the cryptocurrency community in Bali, which were analyzed using PLS-SEM. The findings indicate that Bitcoin halving exerts a favorable and statistically meaningful influence on Government Regulations, Market Sentiment, Cryptocurrency Performance, and Cryptocurrency Prices. Market Sentiment fully mediates the influence of Government Regulations and Cryptocurrency Performance on Cryptocurrency Prices, while Government Regulations and Cryptocurr

Prompt: Build and evaluate 'Bitcoin Halving: How Effective Is It in Driving Cryptocurrency Market Dynamics?' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
