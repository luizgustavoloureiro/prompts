# PD - what-did-credit-market-expect-argentina-default-evidence (2003)

Paper: https://doi.org/10.17016/feds.2003.25

Paper claim (abstract/summary, unproven until replicated): This article explores the expectations of the credit market by developing a parsimonious default swap model, which is versatile enough to disentangle default probability from the expected recovery rate, accommodate counterparty default risk, and allow flexible correlation between state variables. We implements the model to a unique sample of default swaps on Argentine sovereign debt, and found that the risk-neutral default probability was always higher than its physical counterpart, and the wedge between the two was affected by changes in the business cycle, the U.S. and Argentine credit conditions, and the overall strength of the Argentine economy. We also found that major rating agencies had assigned over-generous ratings to the Argentine debt, and they lagged the market in downgrading the debt.

Prompt: Build and evaluate 'What Did the Credit Market Expect of Argentina Default? Evidence from Default Swap Data' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
