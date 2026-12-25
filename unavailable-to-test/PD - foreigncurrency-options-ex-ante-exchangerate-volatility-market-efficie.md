# PD - foreigncurrency-options-ex-ante-exchangerate-volatility-market-efficie (1986)

Paper: https://doi.org/10.1111/j.1540-6288.1986.tb01135.x

Paper claim (abstract/summary, unproven until replicated): “The currency option's attraction results from the volatility of foreign‐exchange markets, where rates can move as much as 3 percent in a day” (M. Sesit, Wall Street Journal , April 20, 1984, p. 25). This study compares the foreign‐exchange rate implicit volatility of call options and put options that are written on a foreign currency. These implicit volatilities should be equal, and equal to the volatility of the proportional change in the exchange rate, given that option prices are efficient and that the foreign‐currency option pricing model described by Biger and Hull holds. The foreign‐currency options that are examined in this study are the British pound, Canadian dollar, Japanese yen, Swiss franc, and West German mark. The results of this study support the notions of market efficiency and put‐call parity.

Prompt: Build and evaluate 'FOREIGN‐CURRENCY OPTIONS, EX ANTE EXCHANGE‐RATE VOLATILITY, AND MARKET EFFICIENCY: AN EMPIRICAL TEST' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
