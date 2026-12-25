# PD - optimal-hedging-options-futures-against-price-risk-background (2017)

Paper: https://doi.org/10.3390/mca22010005

Paper claim (abstract/summary, unproven until replicated): On the condition that both futures and options exist in the markets for hedging, this paper examines the optimal hedging strategy under price risk and background risk. Compared with the previous research, which has studied options hedging against basis risk and production risk being extended to options and futures hedging against price risk and background risk, we proposed a model and have taken the budget of buying options into consideration. The model is fairly general and some existing models are special cases of it. We firstly derive the necessary and sufficient conditions that guarantee the optimality of an under-hedge, a full-hedge and an over-hedge of futures for the risk-averse utility. Then, sufficient conditions are stipulated under which an over-hedge is optimal. Furthermore, we propose a program minimizing of tail conditional expectation (TCE), which is inherently equivalent 

Prompt: Build and evaluate 'Optimal Hedging with Options and Futures against Price Risk and Background Risk' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
