# PD - bank-interest-margin-multiple-shadow-banking-activities-capital (2018)

Paper: https://doi.org/10.3390/ijfs6030063

Paper claim (abstract/summary, unproven until replicated): In this paper, we develop a contingent claim model to evaluate a bank’s equity and liabilities that integrates the premature default risk conditions with loan rate-setting behavioral mode and multiple shadow banking activities under capital regulation. The barrier options theory of corporate security valuation is applied to the contingent claims of a bank. The barrier reports that default can occur at any time before the maturity date. We focus on a type of earning-asset portfolio, consisting of balance-sheet banking activities of loans and liquid assets and shadow banking activities of wealth management products (WMPs) and entrusted loans (ELs). The optimal bank interest margin, i.e., the spread between the loan rate and the deposit rate, is derived and analyzed. The results provide an alternative explanation for the decline in bank interest margins, which better fits the narrative evid

Prompt: Build and evaluate 'Bank Interest Margin, Multiple Shadow Banking Activities, and Capital Regulation' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
