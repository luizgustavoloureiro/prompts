# PD - does-index-futures-dominate-index-spot-evidence-taiwan (2002)

Paper: https://doi.org/10.1142/s021909150200078x

Paper claim (abstract/summary, unproven until replicated): By utilizing vector error correction model (VECM) and EGARCH model, this article uses 5-minute intraday data to examine the interaction of return and volatility between Taiwan Stock Exchange Capitalization Weighted Stock Index (TAIEX) and the newly introduced TAIEX futures. VECM model shows that there exists bi-directional Granger causality between index spot and index futures markets, but spot market plays a more important role in price discovery. The results of impulse response function and information share indicate that most of the price discovery happens in index spot market. The evidence of EGRACH shows that the impacts of spot and futures innovations are asymmetrical, and the volatility spillovers between spot and futures markets are bi-directional. However, the information flow from spot to futures is stronger. These results suggest that the TAIEX spot market dominates the TAIEX 

Prompt: Build and evaluate 'Does Index Futures Dominate Index Spot? Evidence from Taiwan Market' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
