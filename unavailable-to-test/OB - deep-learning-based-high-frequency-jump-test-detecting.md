# OB - deep-learning-based-high-frequency-jump-test-detecting (2024)

Paper: https://doi.org/10.1108/k-01-2024-0188

Paper claim (abstract/summary, unproven until replicated): Purpose This study aims to tackle the critical issue of detecting stock market manipulation, which undermines the integrity and stability of financial markets globally. Even enhanced with machine learning, traditional statistical methods often struggle to analyze high-frequency trading data effectively due to inherent noise and the limited availability of publicly known manipulation cases. This leads to poor model generalization and a tendency toward over-fitting. Focusing on China's securities market, our study introduces an innovative approach that employs deep learning-based high-frequency jump tests to overcome these challenges and to develop a more effective method for identifying manipulative activities. Design/methodology/approach We employed the “Jump Variation – Time-of-Day” (JV-TOD) non-parametric technique for jump tests on high-frequency data, coupled with the synthetic minor

Prompt: Build and evaluate 'Deep learning-based high-frequency jump test for detecting stock market manipulation: evidence from China’s securities market' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
