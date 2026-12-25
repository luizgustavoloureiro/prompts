# OB - crashing-dark-dark-trading-stock-price-crashes (2025)

Paper: https://doi.org/10.1111/jbfa.70016

Paper claim (abstract/summary, unproven until replicated): Equity trading volume is increasingly moving from stock exchanges to off‐exchange dark venues. Theory provides opposing predictions about the association between dark trading and stock price crash risk. Arbitrage cost arguments predict a positive relation, whereas the price efficiency theory predicts a negative relation. Our results support the former: Dark trading significantly increases stock price crash risk. This result is economically meaningful and robust to using an exogenous shock to dark trading to address endogeneity concerns. Further, in the weeks of and after a stock price crash, abnormal trading volume and trade size increase on dark venues, and this effect is greater for stocks with higher institutional ownership and worse earnings news in the crash week. In sum, this study introduces a novel feature, extreme negative stock returns from dark pool trading, and also contribut

Prompt: Build and evaluate 'Crashing in the Dark? Dark Trading and Stock Price Crashes' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
