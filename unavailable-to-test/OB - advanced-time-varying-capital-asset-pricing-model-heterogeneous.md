# OB - advanced-time-varying-capital-asset-pricing-model-heterogeneous (2024)

Paper: https://doi.org/10.3390/math13010041

Paper claim (abstract/summary, unproven until replicated): The capital asset pricing model (CAPM) is a foundational asset pricing model that is widely applied and holds particular significance in the globally influential Chinese stock market. This study focuses on the banking sector, enhancing the performance of the CAPM and further assessing its applicability within the Chinese stock market context. This study incorporates a heterogeneous autoregressive (HAR) component into the CAPM framework, developing a CAPM-HAR model with time-varying beta coefficients. Empirical analysis based on high-frequency data demonstrates that the CAPM-HAR model not only enhances the capability of capturing market fluctuations but also significantly improves its applicability and predictive accuracy for stocks in the Chinese banking sector.

Prompt: Build and evaluate 'An Advanced Time-Varying Capital Asset Pricing Model via Heterogeneous Autoregressive Framework: Evidence from the Chinese Stock Market' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
