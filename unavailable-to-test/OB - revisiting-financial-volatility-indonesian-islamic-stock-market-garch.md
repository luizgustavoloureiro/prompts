# OB - revisiting-financial-volatility-indonesian-islamic-stock-market-garch (2023)

Paper: https://doi.org/10.22146/jieb.v38i2.5704

Paper claim (abstract/summary, unproven until replicated): Introduction/main objectives: The aim of this research is to study the impact of macroeconomic variables on the Indonesian Islamic stock market’s volatility. Background issues: To predict the stock market’s volatility, daily or high-frequency data has been applied to the model’s explanatory variables with the same data frequency. However, when it comes to the macroeconomic variables as volatility drivers, the data is low-frequency, such as weekly, monthly, or quarterly. The current study uses a model which treats the data equally. Novelty: This study employs the mixed data sampling (MIDAS) model, which allows data from multiple frequencies to be included in the same model. This model can combine daily stock returns’ data with monthly or quarterly macro­economic data. Hence, this is the first paper to study the determinants of the volatility of Indonesia's Islamic stock index using GARCH-

Prompt: Build and evaluate 'Revisiting Financial Volatility in the Indonesian Islamic Stock Market: GARCH – MIDAS Approach' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
