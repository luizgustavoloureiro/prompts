# PD - revisiting-structural-modeling-credit-riskevidence-credit-default-swap (2016)

Paper: https://doi.org/10.3390/jrfm9020003

Paper claim (abstract/summary, unproven until replicated): The ground-breaking Black-Scholes-Merton model has brought about a generation of derivative pricing models that have been successfully applied in the financial industry. It has been a long standing puzzle that the structural models of credit risk, as an application of the same modeling paradigm, do not perform well empirically. We argue that the ability to accurately compute and dynamically update hedge ratios to facilitate a capital structure arbitrage is a distinctive strength of the Black-Scholes-Merton’s modeling paradigm which could be utilized in credit risk models as well. Our evidence is economically significant: We improve the implementation of a simple structural model so that it is more suitable for our application and then devise a simple capital structure arbitrage strategy based on the model. We show that the trading strategy persistently produced substantial risk-adjusted 

Prompt: Build and evaluate 'Revisiting Structural Modeling of Credit Risk—Evidence from the Credit Default Swap (CDS) Market' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
