# PD - corporate-payout-policy-credit-risk-evidence-credit-default (2021)

Paper: https://doi.org/10.1287/mnsc.2020.3753

Paper claim (abstract/summary, unproven until replicated): We examine whether and how payout policy affects credit risk using evidence from the credit default swap (CDS) market. CDS spreads increase substantially in response to announcements of dividend cuts, especially during recessions and among firms experiencing financial distress. CDS spreads also react more strongly to permanent and less anticipated dividend cuts. The size of the CDS reaction is more pronounced for financial firms, which are inherently more opaque. In contrast, CDS spreads react weakly to dividend raises and share repurchases. The results show that the information effect of dividend changes dominates the wealth-transfer effect. This paper was accepted by Kay Giesecke, finance.

Prompt: Build and evaluate 'Corporate Payout Policy and Credit Risk: Evidence from Credit Default Swap Markets' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
