# OB - estimating-value-at-risk-expected-shortfall-metal-commodities (2023)

Paper: https://doi.org/10.69554/ejlu3289

Paper claim (abstract/summary, unproven until replicated): The metal markets have become extremely competitive and highly volatile due to financial globalisation. Therefore, in this study, the Value-at-Risk (VaR) and expected shortfall (ES) are estimated for the metal markets. A two-stage dynamic extreme value theory (EVT) method has been adopted along with the GARCH (1, 1) model to identify the pre-specified threshold for the metal market by using high-frequency returns data of 15-minute intervals ranging from 1st January, 2018 to 24th September, 2021, which provides accurate information about metal market volatility and tail distribution. Moreover, the empirical findings confirm the presence of a high level of volatility persistence in the metal market, especially in the financial returns of gold. Furthermore, silver metal returns exhibit the highest VaR compared to other metals in the market. The empirical results could assist financial inves

Prompt: Build and evaluate 'Estimating Value-at-Risk and expected shortfall of metal commodities: Application of GARCH-EVT method' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
