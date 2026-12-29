# PD - impact-debt-covenant-violation-credit-default-swap-spreads (2017)

Paper: https://doi.org/10.2139/ssrn.2893672

Paper claim (abstract/summary, unproven until replicated): We investigate the implications of the transfer of creditor rights from borrowers to lending banks upon debt covenant violation (DCV) for CDS spreads, using a DealScan sample of borrowing firms that are referenced in credit default swap (CDS) contracts. As an identification strategy, we employ a regression discontinuity design, which allows us to disentangle the effect of control right transfer from the influence of other fundamental information. We find that DCV induces an average 10.35 (10.12) percent increase in CDS spreads on the first trading day (the first three trading days) subsequent to borrowers’ SEC filing dates. Further analyses indicate that the increase in CDS spreads is more pronounced for banks holding more foreign exchange derivatives. We also find that analyst following mitigates the impact of DCV on CDS spreads. Overall, our results are in line with the view that when 

Prompt: Build and evaluate 'The Impact of Debt Covenant Violation on Credit Default Swap Spreads' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
