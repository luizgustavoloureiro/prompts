# PD - predicting-credit-default-swap-cds-returns-machine-learning (2018)

Paper: https://doi.org/10.32473/ufjur.v20i1.106275

Paper claim (abstract/summary, unproven until replicated): Credit Default Swaps (“CDS”) are contracts that insure one party against default in an underlying financial instrument, usually a bond. Therefore, the price of CDS reflects the perceived risk of default in an underlying financial instrument. This project applied Support Vector Machines (“SVMs”) to the prediction of CDS price changes for several individual companies across time. Previous research applying SVMs to predicting CDS prices used historical CDS prices as model inputs. This project proposed and applied several new input variables. Tests over a period of several years, across a group of CDS time-series, indicate that a combined model which uses the new input variables in addition to historical CDS price changes outperforms models that only use historical CDS price changes.

Prompt: Build and evaluate 'Predicting Credit Default Swap (CDS) Returns with Machine Learning' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
