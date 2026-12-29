# OB - determinants-dynamics-bidask-spreads-london-stock-exchange (1996)

Paper: https://doi.org/10.1111/j.1475-6803.1996.tb00220.x

Paper claim (abstract/summary, unproven until replicated): We analyze the effect of various factors on the size of spreads on the London Stock Exchange since “Big Bang” and find that the price of a security, volume of transactions, risk associated with security returns, and degree of competition among market makers explain 91 percent of the cross‐sectional variation in spreads. The results are consistent with the argument that the inside spread encompasses the order‐processing, inventory‐adjustment, and adverse‐information cost of spreads. We also investigate the speed at which spreads move toward their normal levels after a temporary deviation. Although the speed of adjustment varies across firms, the cross‐sectional median of 0.896 indicates it takes more than one period (day) for the adjustment to be completed. The volume of transactions and the degree of competition among market makers are the significant factors that affect the speed of cor

Prompt: Build and evaluate 'THE DETERMINANTS AND DYNAMICS OF BID‐ASK SPREADS ON THE LONDON STOCK EXCHANGE' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
