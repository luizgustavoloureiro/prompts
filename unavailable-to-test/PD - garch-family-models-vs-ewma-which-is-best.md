# PD - garch-family-models-vs-ewma-which-is-best (2019)

Paper: https://doi.org/10.46661/revmetodoscuanteconempresa.2662

Paper claim (abstract/summary, unproven until replicated): Nowadays, modeling and forecasting the volatility of stock markets have become central to the practice of risk management; they have become one of the major topics in financial econometrics and they are principally and continuously used in the pricing of financial assets and the Value at Risk, as well as the pricing of options and derivatives. The aim of this article is to compare the GARCH (Generalised Auto Regressive Conditional Heteroskedasticity) family models —GARCH (1.1), GJR-GARCH, PGARCH, EGARCH, and IGARCH— with the EWMA (Exponentially Weighed Moving Average) model in the hope of finding the best model to forecast the volatility of the Moroccan stock-market index MADEX. We use daily returns covering the period between 01/04/1993 and 30/08/2016. We find that the asymmetric model IGARCH following a normal error distribution yields the best forecasting performance results and there

Prompt: Build and evaluate 'GARCH Family Models vs EWMA: Which is the Best Model to Forecast Volatility of the Moroccan Stock Exchange Market?' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
