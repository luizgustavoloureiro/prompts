# OB - predictability-high-frequency-returns-cryptocurrency-markets-adaptive (2025)

Paper: https://doi.org/10.2478/ceej-2025-0003

Paper claim (abstract/summary, unproven until replicated): The objective of this study was to examine the level and behaviour of the weak-form efficiency of the 16 most capitalised cryptocurrencies using intraday data. The study employed martingale difference hypothesis tests utilising the rolling window method. The predictability of high frequency returns varied over time. For most of the time, the cryptocurrencies were unpredictable. Nevertheless, their weak-form efficiency appeared to decrease along with an increase in frequency. In general, most cryptocurrencies were marked by high levels of unpredictability. However, there were some significant differences between the most and least efficient ones. To exploit market inefficiencies, investors should focus on higher frequencies. Higher frequencies should also be a concern to regulators when it comes to ensuring market efficiency.

Prompt: Build and evaluate 'The Predictability of High-Frequency Returns in the Cryptocurrency Markets and the Adaptive Market Hypothesis' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
