# PD - stock-return-effects-accounting-information-institutional-quality (2022)

Paper: https://doi.org/10.33423/jaf.v22i5.5763

Paper claim (abstract/summary, unproven until replicated): This paper examines the implications of accounting information quality (AIQ) and institutional quality (INQ) for stock return. We sample 39,490 listed firms across 45 countries and employ System GMM estimator as a methodological approach to shed further light on the accounting information quality-stock return nexus by examining the complex interaction between three key variables: AIQ and INQ and stock return. The results show that INQ improves AIQ which in turn impacts on stock returns in countries with high bureaucratic quality and legislative strength. Our analysis further shows that firm cash flows are more persistent than earnings showing that cash flows provide better indication of long-term sustainability of a firm than earnings. There is evidence to suggest that conservative accounting results in reversal of reported losses in future periods.

Prompt: Build and evaluate 'Stock Return Effects of Accounting Information and Institutional Quality' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
