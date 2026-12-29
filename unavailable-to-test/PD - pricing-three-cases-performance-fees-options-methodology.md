# PD - pricing-three-cases-performance-fees-options-methodology (2019)

Paper: https://doi.org/10.1108/mf-03-2019-0143

Paper claim (abstract/summary, unproven until replicated): Purpose Prior research has demonstrated that investment management performance fees have the characteristic of a call option. It is important to examine whether these performance fees are consistent with traditional fee structures used by investment managers. It is also worth examining whether clients or managers benefit significantly more than the other party under performance fee structures. The paper aims to discuss these issues. Design/methodology/approach The authors use Black-Scholes options pricing methodology to examine three cases of performance fee structures. The Absolute Hurdle case examines the fee structure where the manager receives a portion of the return over a pre-defined absolute rate of return. The Benchmark Relative Hurdle case shows a fee structure based on performance in excess of the return of a benchmark portfolio. The Breakeven Relative Hurdle case illustrates t

Prompt: Build and evaluate 'Pricing three cases of performance fees using options methodology' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
