# PD - investor-overreaction-earnings-surprises-postearningsannouncement-reve (2019)

Paper: https://doi.org/10.1111/1911-3846.12491

Paper claim (abstract/summary, unproven until replicated): Prior literature suggests that the market underreacts to the positive correlation in a typical firm's seasonal earnings changes, which leads to a post‐earnings‐announcement drift (PEAD) in prices. We examine the market reaction for a distinct set of firms whose seasonal earnings changes are uncorrelated and show that the market incorrectly assumes that the earnings changes of these firms are positively correlated. We also document that positive (negative) seasonal earnings changes in the current quarter are associated with negative (positive) abnormal returns in the next quarter. Thus, we observe a reversal of abnormal returns, consistent with a systematic overreaction to earnings, rather than the previously documented PEAD. Additional analysis indicates that financial analysts similarly overestimate the autocorrelation of these firms, although to a lesser extent. We also find that the m

Prompt: Build and evaluate 'Investor Overreaction to Earnings Surprises and Post‐Earnings‐Announcement Reversals' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
