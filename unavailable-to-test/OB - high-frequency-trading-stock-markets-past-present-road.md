# OB - high-frequency-trading-stock-markets-past-present-road (2023)

Paper: https://doi.org/10.1177/22297561231159230

Paper claim (abstract/summary, unproven until replicated): High-frequency trading (HFT) is one of the most significant recent developments in the financial markets. This study aims to assess the present status of HFT in stock markets in India and across the world to identify subjective areas that can be used for carrying out research in HFT in relation to stock markets operating in India. The study will help to bring out significant areas of research gap which can help to regulate the HFT without much impact on the retail investors by reducing the leveraging effect of the prices. With the use of major studies that have highest citations during the previous ten years in the area of HFT, the regulatory measures and their impact on HFT were found to be an interesting area of research that is left unexplored. This study on whole has provided clear synthesis of HFT and its impact on stock markets over the decade which has helped to identify significa

Prompt: Build and evaluate 'High-frequency Trading and Stock Markets: Past, Present and the Road Ahead' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
