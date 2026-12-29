# PD - municipal-green-bond-yield-behaviour (2022)

Paper: https://doi.org/10.5937/ekopre2204206j

Paper claim (abstract/summary, unproven until replicated): The aim of this paper is to study municipal green bonds as fixed-income instruments used for environmentally friendly projects. This research was motivated by the absence of an effective global CO2 pricing scheme, making green bonds one of the most important instruments to tackle climate change. After an overview of the U.S. municipal green bond market, yields of municipal green bonds vs. ordinary municipal bonds were analysed. S&P U.S. Municipal Green Bond Index and S&P U.S. Municipal Bond Index were used in the study. The methodological framework includes a review of relevant literature, descriptive statistics with correlation analysis and hypotheses testing. As initially expected, significant positive correlation between green bond and ordinary bond yields was found, where green municipal bonds generate slightly lower yields than otherwise similar ordinary bonds. The existence of a st

Prompt: Build and evaluate 'Municipal green bond yield behaviour' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
