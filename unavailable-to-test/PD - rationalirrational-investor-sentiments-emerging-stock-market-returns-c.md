# PD - rationalirrational-investor-sentiments-emerging-stock-market-returns-c (2017)

Paper: https://doi.org/10.1177/0972652717722083

Paper claim (abstract/summary, unproven until replicated): This study investigates the dynamic relationship between rational and irrational consumer-business sentiments and stock returns in an emerging stock market, Turkey. Consumer and business sentiments are divided into two components: rational and irrational sentiments. Then, the dynamic interactions and the impact of the sentiments on stock returns are examined. The fundamental economic variables used in the study consist of business conditions, economic risk premium, country risk, exchange rate risk, country growth rate, inflation rate, and terms of trade. The results show that Istanbul Stock Exchange (ISE)-100 index returns are positively and significantly affected by the rational sentiments of both consumers and businesses. JEL Classification: G02, G12, G150

Prompt: Build and evaluate 'Rational–Irrational Investor Sentiments and Emerging Stock Market Returns: A Comparison from Turkey' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
