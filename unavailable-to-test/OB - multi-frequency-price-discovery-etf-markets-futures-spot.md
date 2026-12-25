# OB - multi-frequency-price-discovery-etf-markets-futures-spot (2026)

Paper: https://doi.org/10.47260/bae/1321

Paper claim (abstract/summary, unproven until replicated): This study empirically investigates the price discovery mechanism within the Taiwanese Exchange-Traded Fund (ETF) market by examining the dynamic lead-lag relationships between ETF futures, spot prices, and Net Asset Value (NAV). Focusing on three major ETFs (Yuanta Taiwan 50, Yuanta High Dividend, and Cathay Sustainable High Dividend) from August 2023 to August 2024, multi-frequency datasets are analyzed using Granger causality tests. Results reveal heterogeneous price discovery patterns across ETFs. For the Yuanta High Dividend ETF (0056) and Cathay Sustainable High Dividend ETF (00878), futures prices exhibit a dominant informational role, significantly leading spot prices and NAV, particularly in high-frequency (5-minute) data. In contrast, for the Yuanta Taiwan 50 ETF (0050), the price discovery process is more complex, with spot prices and NAV exerting a stronger causal influence o

Prompt: Build and evaluate 'Multi-frequency Price Discovery in ETF Markets: Futures, Spot, and Net Asset Value Dynamics' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
