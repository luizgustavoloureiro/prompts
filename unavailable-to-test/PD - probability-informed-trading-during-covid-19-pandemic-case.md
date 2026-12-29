# PD - probability-informed-trading-during-covid-19-pandemic-case (2023)

Paper: https://doi.org/10.1186/s40854-022-00415-9

Paper claim (abstract/summary, unproven until replicated): Using data from the Bucharest Stock Exchange, we examine the factors influencing the probability of informed trading (PIN) during February—October 2020, a COVID-19 pandemic period. Based on an unconditional quantile regression approach, we show that PIN exhibit asymmetric dependency with liquidity and trading costs. Furthermore, building a customized database that contains all insider transactions on the Bucharest Stock Exchange, we reveal that these types of orders monotonically increase the information asymmetry from the 50th to the 90th quantile throughout the PIN distribution. Finally, we bring strong empirical evidence associating the level of information asymmetry to the level of fake news related to the COVID-19 pandemic. This novel result suggests that during episodes when the level of PIN is medium to high (between 15 and 50%), any COVID-19 related news classified as misinformat

Prompt: Build and evaluate 'Probability of informed trading during the COVID-19 pandemic: the case of the Romanian stock market' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
