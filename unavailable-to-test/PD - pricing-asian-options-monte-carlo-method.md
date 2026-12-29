# PD - pricing-asian-options-monte-carlo-method (2021)

Paper: https://doi.org/10.52171/2076-0515_2021_13_02_107_112

Paper claim (abstract/summary, unproven until replicated): The paper is the Computational Finance project on pricing Asian options with the Monte-Carlo method. The certain discounted payoff formula is given under the risk-neutral density. The author reviews the arithmetic sampling payoff formula for fixed and floating strikes; the geometric sampling payoff formula for the fixed and floating strikes. In both cases the author use the Euler-Maruyama scheme for simulating the underlying stock price using the following set of data: today’s stock price S0 = 100; strike K = 100; time to expiry (T − t) = 1 year; volatility σ = 20%; constant risk-free interest rate r = 5%. As a result following is produced: outline of the numerical procedure; appropriate tables, comparisons and error graphs; analysis of observations and problems encountered.

Prompt: Build and evaluate 'Pricing Asian Options with Monte-Carlo Method' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
