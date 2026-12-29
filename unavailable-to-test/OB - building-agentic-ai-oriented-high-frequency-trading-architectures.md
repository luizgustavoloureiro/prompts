# OB - building-agentic-ai-oriented-high-frequency-trading-architectures (2025)

Paper: https://doi.org/10.48175/ijarsct-23454

Paper claim (abstract/summary, unproven until replicated): High-frequency trading requires infrastructure that combines speed, accuracy, and responsiveness to respond in microseconds to volatile market activity. The strategy is to create smart, low-latency backend infrastructure using C# that integrates autonomous agents as their hub of executing and calibrating trades in real time. These agents facilitate responsive decision-making and continuous system calibration, providing an unparalleled edge over conventional rule-based systems. The design exploits low-overhead design patterns, efficient memory management, and .NET-native concurrency models to meet the performance and reliability requirements needed in uncertain trading environments. By combining intelligent automation with performance-aware engineering, the system provides scalable, fault-tolerant, and high-throughput execution infrastructure suitable for fast-paced financial markets.

Prompt: Build and evaluate 'Building Agentic AI-Oriented High-Frequency Trading Architectures in C#: Low-Latency Design Patterns' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
