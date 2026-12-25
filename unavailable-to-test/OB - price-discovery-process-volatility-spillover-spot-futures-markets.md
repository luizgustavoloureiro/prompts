# OB - price-discovery-process-volatility-spillover-spot-futures-markets (2010)

Paper: https://doi.org/10.1177/0256090920100205

Paper claim (abstract/summary, unproven until replicated): This paper analyses information-based superiority of markets mainly with an objective of exploring arbitrage opportunities. It attempts to determine the lead-lag relationship between spot and futures markets in the Indian context by using high frequency price data of twelve individual stocks, observed at one-minute interval. The study applies the concept of co-integration and establishes the spot-futures relationship using Vector Error Correction Mechanism (VECM) represented by EGARCH framework. To study the price discovery process in the two markets, five lags each of one-minute resolution for nine individual stocks and four lags for the remaining three stocks are chosen. The key results of the study are given below: There is a contemporaneous and bi-directional lead-lag relationship between the spot and futures markets. A feedback mechanism of short life is functional between the two m

Prompt: Build and evaluate 'Price Discovery Process and Volatility Spillover in Spot and Futures Markets: Evidences of Individual Stocks' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
