# PD - investigating-price-discovery-efficiency-indian-equity-futures-market (2006)

Paper: https://doi.org/10.1177/0971890720060206

Paper claim (abstract/summary, unproven until replicated): Price discovery and risk transfer (i.e. hedging) have been considered as the pivot functions of the futures market. A market is said to be weak form efficient if the current market price and past price are uncorrelated (i.e. the asset price movements are random). A market is known as semi-strong efficient, if it absorbs and reflects the market information as well as the public information (viz., corporate actions, political announcement, etc.). Strong form efficient market is one which neglects the chances of even insiders to make abnormal profits on the basis of first hand information. Efficient price discovery in the futures market has many advantages for the traders as well as for the regulators. The current study is an attempt to investigate whether Indian equity futures market is efficient and to study whether it provides any significant information during the high-volatility period

Prompt: Build and evaluate 'Investigating the Price Discovery Efficiency of Indian Equity Futures Market' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
