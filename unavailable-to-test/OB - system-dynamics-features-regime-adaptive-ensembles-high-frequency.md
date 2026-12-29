# OB - system-dynamics-features-regime-adaptive-ensembles-high-frequency (2026)

Paper: https://doi.org/10.61838/msesj.342

Paper claim (abstract/summary, unproven until replicated): This study introduces a novel multi-modal machine learning framework for high-frequency EURUSD trading that combines regime-adaptive ensemble approaches with system dynamics features. We develop seven system dynamics features—RiskIndex, CarryFlow, CapIn, CapOut, FlowPressure, FairValue_px, and Mispricing—that illustrate the small-scale functioning of the market. Our RAGe-ENS (Regime-Adaptive Gradient Ensemble) approach adjusts the weights of Transformer and XGBoost forecasts according on their ability to identify regimes and their agreement with actual results. Utilizing 4-hour EURUSD data from 2012 to 2025 (20,119 observations), we examine many models over three time periods (1, 3, and 6 periods). RAGe-ENS performs exceptionally well, according to the results, with Sharpe ratios of 2.91 (H=1), 1.41 (H=3), and 1.47 (H=6). Compared to the performance of individual models, this is far supe

Prompt: Build and evaluate 'System Dynamics Features and Regime-Adaptive Ensembles for High-Frequency Currency Trading: A Multi-Modal Machine Learning Approach' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

## Exact rules to implement
State the exact signal, entry/exit, universe, rebalance schedule, position sizing and every parameter with its default and the range you will test; flag any rule the paper leaves ambiguous and the choice you made. Costs: fees+spread+slippage at {0,5,10,25} bps per trade (intraday/options/perps: state bps, funding, borrow and latency separately); financing on any leverage at T-bill+spread. Gross and net both reported.

## Deterministic backtest
Deterministic, unit-tested implementation (fixed seed, next-bar fills, adjusted prices, no look-ahead in features, universe or corporate actions; signal uses only data <= t). Unit tests for signal, sizing, rebalance and endpoint/special cases. State sample, survivorship handling, and every ambiguity vs the paper.

## Results table (required)
Strategy vs benchmark (SPY / equal-weight / classic baseline as appropriate): total return, CAGR, volatility, Sharpe, Sortino, max drawdown, Calmar, win rate, turnover, number of trades, average/max exposure, benchmark return/Sharpe, and gross vs net of fees, spread, slippage and financing/borrow.

## Validation
In-sample vs out-of-sample/walk-forward split, parameter sensitivity across the stated ranges (full grid, not just the winner), regime/subperiod breakdown, and multiple-testing awareness (how many variants were tried). Output the equity curve and drawdown series (data + chart) for strategy vs benchmark.

## Verdict and kill criteria
State kill criteria before running: what net out-of-sample result means the strategy fails. Compare your net result with the paper's claimed result and explain the gap (costs, sample, universe, look-ahead, multiple testing, exposure/beta rather than alpha). Skeptical note: headline performance in the abstract looks extraordinary; treat as unproven until replicated after costs.
