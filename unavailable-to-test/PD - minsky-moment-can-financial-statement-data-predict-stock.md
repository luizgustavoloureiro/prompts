# PD - minsky-moment-can-financial-statement-data-predict-stock (2021)

Paper: https://doi.org/10.1002/jcaf.22495

Paper claim (abstract/summary, unproven until replicated): The Financial Instability Hypothesis posits that debt, and the validation of debt characterizes the state of the economy. A Minsky Moment is a swift collapse of asset prices after a long period of debt‐fueled growth. Current literature lacks empirical analysis to validate the Financial Instability Hypothesis with respect to stock market crashes and financial crises. Based on Vercelli’s (2009) interpretation, Minskys’ characterization of debt validation is based on two indices. This first index depicts the current liquidity of a firm. The second index depicts the expected solvency of a firm. Both the liquidity index and the solvency index can be calulated using financial statement data. Using Compustat data from 1982 to 2015 in a probit regression model, this paper supports how the role of debt and how the change in the validation of debt predict a stock market crash and an onset of a rec

Prompt: Build and evaluate 'In a Minsky Moment, can financial statement data predict stock market crashes and recessions?' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
