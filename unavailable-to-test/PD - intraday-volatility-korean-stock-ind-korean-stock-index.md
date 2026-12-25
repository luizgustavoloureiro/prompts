# PD - intraday-volatility-korean-stock-ind-korean-stock-index (2002)

Paper: https://doi.org/10.1108/jdqs-01-2002-b0003

Paper claim (abstract/summary, unproven until replicated): This paper tries to find the information flow between KOSPI200 Index and KOSPI200 Futures more accurately by considering two models. First, three-stage least-squares regression is used to estimate lead and lag relationships based on the representation of a simultaneous-equations model because futures and cash returns may affect each other contemporaneously. Secondly, a bivariate GARCH model is used because the lead-lag relationships between the two markets should consider not only return itself but also return volatility. The results from the first regression suggest that KOSPI200 futures returns and the index are simultaneously related and that the lead from futures to cash returns extends for about 40 minutes and the lead from cash to futures returns extends for about 30 minutes, which means the lead-lag relationship between the two markets are not unidirectional. I find from the analy

Prompt: Build and evaluate 'Intraday Volatility in the Korean Stock Ind and Korean Stock Index Futures Markets' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
