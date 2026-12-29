# PD - cmlf-stock-return-prediction-model-enhanced-fine-grained (2026)

Paper: https://doi.org/10.1051/itmconf/20268903008

Paper claim (abstract/summary, unproven until replicated): The Comparative Multi-granularity Learning Framework (CMLF) can be effectively used in the context of stock price trend prediction research, to overcome the problem of mismatch between fine-grained data and coarse-grained prediction targets by incorporating stock data at varying temporal resolutions. The current CMLF method, however, mainly aims at identifying the temporal patterns of fine-grained data by modelling a single time-step secondary input with a two-layer Gated Recurrent Unit (GRU) network, but ignores the statistical properties -captured in intraday fine- grained data. The absence of this results in loss of valuable information limiting the overall predictive ability of the model. To overcome this shortcoming, this paper uses extreme values and the average statistics during the fine-grained stage of data processing, which is the effective combination of such statistical chara

Prompt: Build and evaluate 'CMLF Stock Return Prediction Model Enhanced with Fine-Grained Statistical Feature Fusion' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
