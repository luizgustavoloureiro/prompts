# PD - forecasting-bdi-sea-freight-shipment-cost-vix-investor (2023)

Paper: https://doi.org/10.3390/math11051242

Paper claim (abstract/summary, unproven until replicated): Prediction of the economy in global markets is of crucial importance for individuals, decisionmakers, and policies. To this end, effectiveness in modeling and forecasting the directions of such leading indicators is of crucial importance. For this purpose, we analyzed the Baltic Dry Index (BDI), Investor Sentiment Index (VIX), and Global Stock Market Indicator (MSCI) for their distributional characteristics leading to proposed econometric methods. Among these, the BDI is an economic indicator based on shipment of dry cargo costs, the VIX is a measure of investor fear, and the MSCI represents an emerging and developed county stock market indicator. By utilizing daily data for a sample covering 1 November 2007–30 May 2022, the BDI, VIX, and MSCI indices are investigated with various methods for nonlinearity, chaos, and regime-switching volatility. The BDS independence test confirmed depend

Prompt: Build and evaluate 'Forecasting BDI Sea Freight Shipment Cost, VIX Investor Sentiment and MSCI Global Stock Market Indicator Indices: LSTAR-GARCH and LSTAR-APGARCH Models' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
