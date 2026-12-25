# PD - determinants-adr-returns-before-after-domestic-stock-seasoned (2011)

Paper: https://doi.org/10.3846/16111699.2011.573264

Paper claim (abstract/summary, unproven until replicated): This paper examines the critical determinants of American depository receipt (ADR) returns before and after domestic stock seasoned equity offerings (SEOs) for Asian and Latin American emerging economies during 1990–2007, which has never been probed in related issues. We employ the Time Series Cross Section Regressions and General Method of Moments methods to document that domestic stock returns play a vital role in explaining Latin American ADR returns, while US investor sentiment is crucial in explaining Asian ADR returns. Local investor sentiment is found to be considerably important than domestic stock returns in Asian ADR returns, while Latin American local investor sentiment (US investor sentiment) is more important before (after) domestic stock SEOs. The results do not support the view that ADR-reconciled earnings per share (EPS) and stock EPS provide significant information to ex

Prompt: Build and evaluate 'DETERMINANTS OF ADR RETURNS BEFORE AND AFTER DOMESTIC STOCK SEASONED EQUITY OFFERINGS: EVIDENCE FROM ASIAN AND LATIN AMERICAN EMERGING MARKETS / DEPOZITORINIŲ PAKVITAVIMŲ PASISKIRSTYMAS: AZIJOS IR LOTYNŲ AMERIKOS RINKOSE' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
