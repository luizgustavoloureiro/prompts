# OB - effect-fragmentation-trading-market-quality-uk-equity-market (2015)

Paper: https://doi.org/10.1002/jae.2438

Paper claim (abstract/summary, unproven until replicated): Summary We investigate the effects of fragmentation in equity markets on the quality of trading outcomes in a panel of FTSE stocks over the period 2008–2011. This period coincided with a great deal of turbulence in the UK equity markets, which had multiple causes that need to be controlled for. To achieve this, we use the common correlated effects estimator for large heterogeneous panels. We extend this estimator to quantile regression to analyse the whole conditional distribution of market quality. We find that both fragmentation in visible order books and dark trading that is offered outside the visible order book lower volatility. But dark trading increases the variability of volatility, while visible fragmentation has the opposite effect, in particular at the upper quantiles of the conditional distribution. The transition from a monopolistic to a fragmented market is non‐monotonic wi

Prompt: Build and evaluate 'The Effect of Fragmentation in Trading on Market Quality in the UK Equity Market' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
