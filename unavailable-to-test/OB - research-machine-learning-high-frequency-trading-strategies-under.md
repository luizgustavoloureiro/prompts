# OB - research-machine-learning-high-frequency-trading-strategies-under (2026)

Paper: https://doi.org/10.71411/eaou.2026.v2i4.1672

Paper claim (abstract/summary, unproven until replicated): In the field of high-frequency quantitative trading for cryptocurrencies, the industry has long fallen into an algorithm arms race centered on deep learning models such as LSTM and Transformer. Researchers excessively pursue marginal improvements in predictive indicators including Mean Squared Error (MSE) and Directional Accuracy, which leads to a widespread dilemma: high prediction accuracy accompanied by poor live trading performance. Taking hourly high-frequency trading of Bitcoin as the research object, this paper constructs a comprehensive transaction cost system covering explicit handling fees, bid-ask spreads and slippage. Adopting the Walk-Forward dynamic backtesting framework, this study systematically compares the performance of traditional time series models, complex deep learning models and transaction cost-aware filtering strategies. The empirical results show that: first, t

Prompt: Build and evaluate 'Research on Machine Learning High-Frequency Trading Strategies Under Transaction Cost' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
