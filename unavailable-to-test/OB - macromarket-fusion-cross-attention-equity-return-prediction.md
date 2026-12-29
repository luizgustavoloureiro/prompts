# OB - macromarket-fusion-cross-attention-equity-return-prediction (2026)

Paper: https://doi.org/10.3390/math14081361

Paper claim (abstract/summary, unproven until replicated): Macroeconomic conditions are widely believed to influence the direction of equity markets, yet most forecasting models either ignore macroeconomic information or incorporate it through a small set of ad hoc predictors. We propose XAttnFusion, a macro–market fusion architecture that jointly learns from high-frequency market data and lower-frequency macroeconomic time series for equity return prediction. The model comprises three branches: a 1D convolutional network that encodes 40-day market windows (price, volume, and technical indicators), a temporal convolutional network that encodes 24-month macro sequences, and a feedforward branch for volume-at-price structure features. These representations are integrated through multi-head cross-attention, in which the current market state queries the macro sequence to produce a fused representation for directional forecasting. We evaluate XAttnFu

Prompt: Build and evaluate 'Macro–Market Fusion with Cross-Attention for Equity Return Prediction' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
