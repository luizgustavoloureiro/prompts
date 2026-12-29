# OB - volatility-forecasting-stock-market-index-based-complex-network (2023)

Paper: https://doi.org/10.1002/for.3049

Paper claim (abstract/summary, unproven until replicated): The existing literature on the volatility forecasting less considered the co‐movement among stock markets from the spatial dimension. This paper builds the hybrid convolutional neural networks (CNNs)–gated recurrent unit (GRU) model for volatility forecasting under high frequency financial data based on transaction information and the topological characteristics constructed through the complex network of multi‐market symbol patterns. The hybrid neural network CNN‐GRU combines the advantages of CNN automatically extracting features for the input indicators and GRU processing long and short‐term serially dependent features, which can better improve the forecasting accuracy. The empirical results show that with the integration of topological characteristics as the indicators based on complex network, the deep learning model has a significant improvement of one‐step and multi‐step volatility

Prompt: Build and evaluate 'Volatility forecasting for stock market index based on complex network and hybrid deep learning model' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
