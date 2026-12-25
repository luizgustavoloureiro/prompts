# OB - is-china-s-new-live-hog-futures-market (2023)

Paper: https://doi.org/10.1111/1467-8489.12542

Paper claim (abstract/summary, unproven until replicated): On 8 January 2021, China's first live‐animal and live‐delivery futures product—in live hogs—was listed on the Dalian Commodity Exchange to serve as a risk management tool. We examine whether this newly established market exhibits good market quality and has realised its primary functions of price discovery and hedging. Our results suggest that the live hog futures market performs its price discovery function well and can hedge between 4% and 27% of the risk in the spot market, even though it is less actively traded, less liquid and more volatile than egg futures markets. To strengthen the hedging function of the live hog futures market, more effort—such as recruiting market makers and introducing night trading sessions—should be exerted to increase and smooth trading and stabilise volatility.

Prompt: Build and evaluate 'Is China's new live hog futures market efficient? Evidence from an analysis of market quality, price discovery and hedging effectiveness' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
