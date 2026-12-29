# PD - portfolio-performance-european-target-prices (2023)

Paper: https://doi.org/10.3390/jrfm16080347

Paper claim (abstract/summary, unproven until replicated): This paper examines the performance of actively managed portfolios constructed using target price recommendations provided by analysts. We propose two methods for constructing portfolios based on Bloomberg’s 12-month target price consensus, which serves as a signal to buy or sell assets. Using a sample of 50 European stocks over a 19-year period (from 1 April 2004 to 31 March 2023), we compare the performance of target-price-based portfolios to traditional alternatives, such as a naïve homogeneous portfolio and the Eurostoxx 50 index, as well as to passive portfolios based on average recommendations. We also look into the mean-variance efficiency of these portfolios and find that all exhibit similar levels of efficiency, which are well below the performance of the theoretical tangent portfolios. Our results indicate that target-price-based portfolios show performance very close to that o

Prompt: Build and evaluate 'Portfolio Performance of European Target Prices' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
