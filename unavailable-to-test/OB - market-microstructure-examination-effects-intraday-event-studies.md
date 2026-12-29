# OB - market-microstructure-examination-effects-intraday-event-studies (1994)

Paper: https://doi.org/10.1111/j.1911-3846.1994.tb00397.x

Paper claim (abstract/summary, unproven until replicated): . This paper examines the implications for intraday event studies of market microstructure factors. It shows how market microstructure factors affect the price process and consequent issues that may arise when event studies are performed over successively shorter time intervals. These issues are examined empirically to determine the most effective way to deal with them. The issues examined are how to deal with time intervals with no trading, the choice of abnormal returns measurement, and the choice of statistical tests to determine if there is a significant price change, the increase in power of the statistical tests that can be attained from examining intraday rather than daily intervals. In conclusion, the best methods to detect price reactions at the intraday level are not the same as those that are currently standard practice for detecting price changes at the daily level. Additiona

Prompt: Build and evaluate 'Market Microstructure: An Examination of the Effects on Intraday Event Studies*' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
