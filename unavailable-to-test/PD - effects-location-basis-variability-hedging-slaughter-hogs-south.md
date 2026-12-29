# PD - effects-location-basis-variability-hedging-slaughter-hogs-south (1973)

Paper: https://doi.org/10.1017/s008130520001102x

Paper claim (abstract/summary, unproven until replicated): The location basis variability aspect of hedging commodities in futures should be of especial concern to Southern hog producers who might contemplate hedging in the live hog futures market. Location basis variability affects hedgers who, like Southern hog producers, are distant from designated futures contract delivery points and cannot, as a practical matter, make (or take) physical delivery to discharge their obligation under a futures contract. To liquidate hedges, Southern producers would have no real alternative but to market hogs locally and purchase offsetting futures contracts. Any change in the spatial relationship of hog prices between the time a hedge was placed and when it was lifted causes a disparity between the intended and actual outcome of the hedge, hence, the term location basis variability. Hedgers with access to a delivery-point market are more or less insulated from

Prompt: Build and evaluate 'Effects of Location Basis Variability on Hedging of Slaughter Hogs in The South' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
