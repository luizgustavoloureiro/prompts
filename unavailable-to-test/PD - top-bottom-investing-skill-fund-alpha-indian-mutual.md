# PD - top-bottom-investing-skill-fund-alpha-indian-mutual (2021)

Paper: https://doi.org/10.1108/irjms-06-2021-0015

Paper claim (abstract/summary, unproven until replicated): Purpose Mutual funds are the second most preferred investment option in India and have garnered considerable research interest. The focus of Indian studies thus far has been restricted to the bottom-up approach of investing which rewards a fund manager for picking winner stocks and generates superior returns. While changing portfolio allocation as per varying macro-trends has been instrumental in generating superior returns, it has not been given the desired attention. This study addresses this important research gap. Design/methodology/approach The authors analyze the industry selection ability of the fund manager on a robust sample by decomposing alpha into alpha due to industry selection and alpha attributable to stock selection. Alpha estimates are computed on a robust sample of 34 open-ended Indian equity mutual funds for a 10-year duration 2011–2020 using three base models of asset

Prompt: Build and evaluate 'Top-bottom investing skill and the fund alpha in Indian mutual fund industry: an empirical investigation' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
