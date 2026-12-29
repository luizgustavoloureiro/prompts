# PD - effects-zoning-housing-option-value (2013)

Paper: https://arxiv.org/abs/1306.6137

Paper claim (abstract/summary, unproven until replicated): The research explores the subject of zoning effect on price value of a house in a certain designated zone. Zoning is defined as a land under planned use. This results in price value of the land. As the area of the land decreases an increase in price occurs. This research does not specify the magnitude of a certain unit by which a housing price will increase or decrease but it estimates the housing option value. This research helps the policy makers to improve long term policy decisions. This research will showcase zoning effects on housing option value for the specific zones in the city of Normal. The observations are taken for different parcels of total neighborhoods in the city of Normal. This research will use hedonic model for conducting a regression analysis on the subject. The hypothesis taken into consideration before starting the research is to prove that more 50 percent variatio

Prompt: Build and evaluate 'Effects Of Zoning On Housing Option Value' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
