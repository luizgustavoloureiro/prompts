# OB - international-linkages-emerging-market-index-futures-under-closure (2022)

Paper: https://doi.org/10.1108/mf-04-2022-0191

Paper claim (abstract/summary, unproven until replicated): Purpose This study examines the dynamic linkages between the Indian Nifty index futures traded on the offshore Singapore Exchange (SGX) and US stock indices (DJIA, NASDAQ and S&P 500) under the closure of the spot market for Nifty futures. Design/methodology/approach With high-frequency 5-min overlapping price data, the authors employ the Johansen cointegration test to investigate long-run relationships, the Granger causality test to assess short-run dynamics and the BEKK-GARCH model for volatility spillover investigation. Findings The empirical findings reveal that the SGX Nifty futures market is cointegrated with the US DJIA market. The US DJIA stock index strongly influences the price discovery of SGX Nifty futures and past innovations in the US markets strongly impact the current volatility of SGX Nifty futures. Practical implications Findings from this study have significant implica

Prompt: Build and evaluate 'International linkages of emerging market index futures, under the closure of underlying spot market – evidence from Indian Nifty futures' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
