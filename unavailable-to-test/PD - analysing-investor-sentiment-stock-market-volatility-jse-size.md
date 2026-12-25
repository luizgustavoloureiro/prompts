# PD - analysing-investor-sentiment-stock-market-volatility-jse-size (2025)

Paper: https://doi.org/10.1057/s41283-025-00165-9

Paper claim (abstract/summary, unproven until replicated): During periods of economic uncertainty, investors often display irrational behaviour that amplifies market volatility. To examine the validity of this growing assertion, this study investigated the Johannesburg Stock Exchange (JSE) from January 2000 to end of December 2023, focusing on how investor sentiment affects market volatility, with consideration of differing effects based on firm size. Utilizing a GARCH-MIDAS framework which allows for the decomposition of volatility into short-run and long-run components, the research examined whether investor sentiment significantly influences stock market volatility in South Africa. The analysis revealed that small- and mid-cap indices are particularly sensitive to shifts in investor sentiment in the short run. In contrast, the long-run volatility of mid-cap stocks is significantly influenced by macroeconomic factors, particularly inflation an

Prompt: Build and evaluate 'Analysing investor sentiment and stock market volatility of the JSE size-based indices: a GARCH-MIDAS approach' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
