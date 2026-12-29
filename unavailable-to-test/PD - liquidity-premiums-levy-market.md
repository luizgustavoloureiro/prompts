# PD - liquidity-premiums-levy-market (2015)

Paper: https://doi.org/10.5539/jmr.v7n4p62

Paper claim (abstract/summary, unproven until replicated): This paper gives a theorem for the continuous time super-replication cost of European options where the stock price follows an exponential L\'{e}vy process. Under a mild assumption on the legend transform of the trading cost function, the limit of the sequence of the discrete super-replication cost is proved to be greater than or equal to an optimal control problem. The main tool is an approximation multinomial scheme based on a discrete grid on a finite time interval [0,1] for a pure jump L\'{e}vy model. This multinomial model is constructed similar to that proposed by (Szimayer {\&} Maller, Stoch. Proce. {\&} Their Appl., 117, 1422-1447, 2007). Furthermore, it is proved that the existence of a liquidity premium for the continuous-time model under a L\'{e}vy process. This paper concentrates on the L\'{e}vy processes with infinitely many jumps in any finite time interval. The approach ov

Prompt: Build and evaluate 'Liquidity Premiums in a Levy Market' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
