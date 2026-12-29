# OB - price-discovery-process-spot-futures-markets-india-evidence (2025)

Paper: https://doi.org/10.34293/management.v13i1.9256

Paper claim (abstract/summary, unproven until replicated): Purpose: This study examines dynamic nature of relationship among spot (cash) market and its respective futures markets of Nifty & Bank Nifty indices on the Indian stock exchange, with a focus on identifying long-term equilibrium and the direction of price discovery.Methodology: Using daily data from 1stJanuary 2017, to 31stDecember, 2021, the analysis is structured in three stages. First, stationarity of the data is evaluated using Augmented Dickey-Fuller, and further confirmed using Phillips–Perron methods. Second, cointegration analysis is conducted using both Engle and Granger residual-based approach and Johansen-Juselius approach to assess short-run and long-term co-movements between stock prices in spot market and futures prices. Ultimately, temporal relationships and adjustment rates for price imbalances are examined through Vector Error Correction Approach(VECM) methodology.Resul

Prompt: Build and evaluate 'Price Discovery Process in Spot and Futures Markets in India: Evidence from Nifty and Bank Nifty Index' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
