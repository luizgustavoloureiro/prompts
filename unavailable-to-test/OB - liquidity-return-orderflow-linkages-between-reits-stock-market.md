# OB - liquidity-return-orderflow-linkages-between-reits-stock-market (2007)

Paper: https://doi.org/10.1111/j.1540-6229.2007.00194.x

Paper claim (abstract/summary, unproven until replicated): This article represents the first exploration of liquidity and order flow spillovers across New York Stock Exchange stocks and real estate investment trusts (REITs). Impulse response functions and Granger causality tests indicate the existence of persistent liquidity spillovers running from REITs to non‐REITs. Specifically, REIT liquidity indicators are forecastable from non‐REIT ones, at both daily and monthly horizons. I also provide evidence of a liquidity premium inherent in REIT returns. While REIT prices appear to be set efficiently in that neither REIT nor non‐REIT order flows forecast REIT returns, I find that order flows and returns in the stock market negatively forecast REIT order flows. This result is consistent with the notion that real estate markets are viewed as substitute investments for the stock market, which causes down‐moves in the stock market to increase money flow

Prompt: Build and evaluate 'Liquidity, Return and Order‐Flow Linkages Between REITs and the Stock Market' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
