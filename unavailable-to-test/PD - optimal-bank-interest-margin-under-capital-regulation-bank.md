# PD - optimal-bank-interest-margin-under-capital-regulation-bank (2019)

Paper: https://doi.org/10.1108/jfep-12-2017-0124

Paper claim (abstract/summary, unproven until replicated): Purpose This paper aims to develop a barrier cap option model, i.e. a cap option model where default can occur at any time before the maturity date, to evaluate the equity and the default risk of a bank. The model implies the bank as a liquidity provider that one institution carriers out both lending and deposit-taking functions under the same roof. This paper studies the impacts of demand deposits and capital regulation on the optimal bank interest margin, i.e. the spread between the loan rate and the deposit rate. Design/methodology/approach This paper characterizes the bank’s equity value by a barrier cap option framework. In the model, default can occur at any time before the maturity and loan markets are imperfectly competitive. Findings This paper has two main results. First, increases in demand deposits reduce the bank’s interest margin and further increase the bank’s default risk

Prompt: Build and evaluate 'Optimal bank interest margin under capital regulation: bank as a liquidity provider' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
