# PD - statistical-modelling-stock-market-volatility-forecasting-investor-sen (2026)

Paper: https://doi.org/10.54097/r7es1f76

Paper claim (abstract/summary, unproven until replicated): Volatility forecasting plays a fundamental role in risk management, asset allocation and derivative pricing. In the Chinese equity markets, where retail participation is high and arbitrage is limited, the volatility of returns is well documented to be driven by investor sentiment. We construct and document an investor-sentiment index and embed it into an easily reproduced framework for forecasting volatility. The framework combines the GARCH family (GARCH, EGARCH and GJR-GARCH) with a sentiment-augmented mixed-frequency extension (GARCH-MIDAS) and a recurrent-neural-network benchmark (LSTM). Evaluation is carried out out-of-sample using RMSE, MAE and the Diebold–Mariano test. Each step is made concrete and auditable by generating the figures and tables through code that runs on a transparent dataset calibrated to the documented stylized facts of the CSI 300; the same code accepts real in

Prompt: Build and evaluate 'Statistical Modelling of Stock-Market Volatility Forecasting with Investor Sentiment' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
