# OB - implications-fintech-high-frequency-trading-hft-developments-capital (2025)

Paper: https://doi.org/10.58812/wsaf.v3i03.2352

Paper claim (abstract/summary, unproven until replicated): With the rapid development of digital technology, global capital markets are undergoing a major transformation through the emergence of Financial Technology (FinTech) and High-Frequency Trading (HFT). This study aims to examine how these two technologies affect capital market efficiency in various countries. The method used was a Systematic Literature Review (SLR), examining 27 scientific articles published between 2021 and 2025 relevant to the topics of FinTech, HFT, and market efficiency. The results show that the implementation of FinTech and HFT can increase liquidity, transaction speed, and price efficiency through the use of technologies such as trading algorithms, blockchain, and automated trading systems. However, in developing markets, their impact remains limited due to limited digital infrastructure, immature regulations, and low financial literacy. Therefore, technological re

Prompt: Build and evaluate 'Implications of Fintech and High Frequency Trading (HFT) Developments on Capital Market Efficiency: A Systematic Literature Review' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
