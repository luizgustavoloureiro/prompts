# OB - impact-political-speech-cryptocurrency-prices-analysis-bitcoin-price (2025)

Paper: https://doi.org/10.61093/sec.9(3).120-132.2025

Paper claim (abstract/summary, unproven until replicated): In the context of persistent socio-economic challenges and heightened geopolitical tensions, the influence of political communication on cryptocurrency markets has become an increasingly relevant field of inquiry. The present study examines the impact of political speech on Bitcoin price movements, focusing on the February 9, 2024, interview between Vladimir Putin and Tucker Carlson. High-frequency Bitcoin price data against EUR, GBP, and USD from Kraken and Binance (January 1–February 26, 2024) were synchronised with a fully timestamped interview transcript. Multiple linear regression analysis was applied to assess the relationship between speaking turns and price changes, controlling for cross-currency effects. The analysis revealed a statistically significant but weak positive association between Putin’s speaking turns and BTC/EUR price changes, while no significant effects were obser

Prompt: Build and evaluate 'The Impact of Political Speech on Cryptocurrency Prices: An Analysis of Bitcoin Price Non-Synchronization In Turbulent Time of Socioeconomic Challengers' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
