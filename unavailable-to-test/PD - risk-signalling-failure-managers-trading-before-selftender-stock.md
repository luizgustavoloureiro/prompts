# PD - risk-signalling-failure-managers-trading-before-selftender-stock (1998)

Paper: https://doi.org/10.1108/03074359810765363

Paper claim (abstract/summary, unproven until replicated): Outlines previous research on the signalling power of stock repurchases and insider trading activity before stock repurchases. Examines data from a sample of self‐tender stock repurchases used by Comment and Jarrell (1991) to examine the relationship between managers’ trading activity prior to the repurchase announcement and their wealth risk of false signalling. Shows that they buy significantly more shares before at‐risk repurchase announcements (i.e. those where their proportionate ownership will increase and the minimum share price is more than two per cent above the closing market price four days before the announcement) than before not‐at‐risk announcements, and sell less. Supports Comment and Jarrell’s conclusion that signalling strength is greater when managers face a personal risk of false signalling.

Prompt: Build and evaluate 'The risk of signalling failure and managers’ trading before self‐tender stock repurchases' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
