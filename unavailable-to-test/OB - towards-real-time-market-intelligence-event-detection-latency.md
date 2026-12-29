# OB - towards-real-time-market-intelligence-event-detection-latency (2024)

Paper: https://doi.org/10.4038/sjhs.v5i2.73

Paper claim (abstract/summary, unproven until replicated): High Frequency Trading (HFT) relies on millisecond level decisions, where market responsiveness and system latency directly determine profitability. Traditional dashboards offer real-time visualizations but often fail to detect abrupt market shifts or quantify the delays in system reactions. This paper presents an AI-aided Market Pulse and Latency Panel that integrates candlestick pattern recognition, statistical change point analysis, and latency measurement into a unified trader-facing dashboard. The system identifies technical patterns, detects structural regime shifts, and quantifies latency. Experimental evaluations demonstrate that the panel captures both microstructural signals and broader regime changes while exposing critical latency bottlenecks, such as API-induced delays. By combining event detection with latency analytics, the panel advances dashboards beyond descriptive visu

Prompt: Build and evaluate 'Towards Real-Time Market Intelligence: Event Detection and Latency Analysis in High Frequency Trading Dashboards' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
