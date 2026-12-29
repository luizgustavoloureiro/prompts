# PD - gold-vs-bond-what-is-safe-haven-indonesian (2018)

Paper: https://doi.org/10.22146/gamaijb.27775

Paper claim (abstract/summary, unproven until replicated): This study scrutinizes the potency of gold and bonds as safe haven assets for the Indonesian and Malaysian capital markets, because some previous studies have been undertaken in established market settings. The research period for this study was from June 2008 to September 2016. The quantile regression technique was used to analyze the data. The results of this study indicated that gold did not have a role as a safe haven for the Indonesian capital market, but did have a role as the safe haven for the Malaysian capital market. This study also found that Indonesian government bonds, Malaysian government bonds, and Malaysian corporate bonds could not act as safe haven assets. In contrast, corporate bonds in Indonesia had the potency to perform the function of a safe haven for stocks on the Indonesian Stock Exchange.

Prompt: Build and evaluate 'Gold VS Bond: What Is the Safe Haven for the Indonesian and Malaysian Capital Market?' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
