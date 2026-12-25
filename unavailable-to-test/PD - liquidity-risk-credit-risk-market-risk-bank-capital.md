# PD - liquidity-risk-credit-risk-market-risk-bank-capital (2011)

Paper: https://doi.org/10.1108/17439131111122139

Paper claim (abstract/summary, unproven until replicated): Purpose The purpose of this paper is to investigate the relationship between liquidity and credit risk, and employ the findings to estimate the Incremental Risk Charge (IRC), the new credit risk capital add‐on introduced by the Basel Committee for banks' trading books. The IRC estimates are compared with stressed market risk measures, derived from a sample of corporate bond indices encompassing the recent financial crisis. This can determine the extent to which trading book capital would change in stress conditions, under newly proposed rules. Design/methodology/approach The Basel II and the proposed Basel III capital requirements for banks' trading books, with a sample of bond portfolios, are implemented. Findings The findings show that, although the (incremental) credit risk in the trading book may be considerable, the capital needed to absorb market risk‐related losses in stressed sce

Prompt: Build and evaluate 'Liquidity risk, credit risk, market risk and bank capital' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
