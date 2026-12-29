# OB - how-do-ukbased-foreign-exchange-dealers-think-their (2004)

Paper: https://doi.org/10.1002/ijfe.252

Paper claim (abstract/summary, unproven until replicated): This paper summarizes the results of a survey of UK‐based foreign exchange dealers conducted in 1998. It addresses topics in three main areas: the microeconomic operation of the foreign exchange market; the beliefs of dealers regarding the importance, or otherwise, of observable macroeconomic fundamental factors in affecting exchange rates; microstructure factors in FX. We find that heterogeneity of traders' beliefs is evident from the results but that it is not possible to explain such disagreements in terms of institutional detail, rank or trading technique (e.g. technical analysts versus fundamentalists). As expected, non‐observable fundamental factors are thought to dominate short horizon changes in exchange rates, but observable fundamentals are deemed important over much shorter horizons than the mainstream empirical literature would suggest. Finally, market ‘norms’ and behavioural

Prompt: Build and evaluate 'How do UK‐based foreign exchange dealers think their market operates?' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
