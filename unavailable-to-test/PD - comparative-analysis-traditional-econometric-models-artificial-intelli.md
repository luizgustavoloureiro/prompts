# PD - comparative-analysis-traditional-econometric-models-artificial-intelli (2025)

Paper: https://doi.org/10.34121/1028-9763-2025-2-45-52

Paper claim (abstract/summary, unproven until replicated): The article is devoted to a comparative analysis of the effectiveness of traditional econometric models and artificial intelligence models for forecasting the bond yield curve by assessing the forecasting accuracy and resilience to changes in market conditions. The study uses quarterly data from the Federal Reserve Economic Database (FRED) for the period 2011–2024 for ten maturities of US government bonds. The study is relevant in the context of growing volatility in financial markets and the need for accurate forecasts for investment decisions and monetary policy making. Three traditional models (DNS, Svensson, VAR) and three artificial intelligence models (DNN, CNN-LSTM, XGBoost) were compared. Traditional models were parameterized using the least squares method, and artificial intelligence models were parameterized using a sliding window approach and cross-validation. To ensure the st

Prompt: Build and evaluate 'Comparative analysis of traditional econometric models and artificial intelligence models for forecasting the bond yield curve' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
