# OB - order-imbalances-market-efficiency-evidence-pure-order-driven (2026)

Paper: https://doi.org/10.5750/jpm.v19i2.2235

Paper claim (abstract/summary, unproven until replicated): Using a sample of 196 stocks, this study investigates the intraday market efficiency of the National Stock Exchange of India (NSE), a market that is entirely order-driven. The return autocorrelation and variance ratio tests suggest that the hourly returns of stocks at NSE are not serially correlated. Hourly order imbalances (OIBs) are highly persistent up to four lags, and can help in return prediction. Investors appear to follow short-horizon OIBs to conduct counter-vailing trades, and remove serial dependence in short-term returns. A simple order imbalance based trading strategy appears to offer abnormal returns; however, these returns vanish once the trading costs are factored in. Overall, the results indicate that the de-facto market making at NSE is effective.

Prompt: Build and evaluate 'Order Imbalances and Market Efficiency: Evidence from a Pure Order-Driven Market' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
