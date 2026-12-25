# PD - analysis-intraday-quoted-bidask-spreads-futures-markets-evidence (1998)

Paper: https://doi.org/10.1177/031289629802300204

Paper claim (abstract/summary, unproven until replicated): Prior research documents an elevation in bid‐ask spreads at the open and close of trading in futures markets. These findings directly contradict prior literature examining option and equities markets organised as competitive dealer markets, which also document a widening in spreads at the open, but provide evidence of a narrowing at the close. While prior futures market literature has relied on various estimators of bid‐ask spreads, this is the first study to provide evidence on intraday quoted bid‐ask spreads in futures markets. The evidence reported in this paper is consistent with prior equities and options market literature, and suggests that the findings in prior futures market research is driven by the spread estimators used. The primary determinants of bid‐ask spreads (volume & volatility) are both elevated at the open and close of trading, which is similar to patterns documented 

Prompt: Build and evaluate 'An Analysis of Intraday Quoted Bid‐Ask Spreads in Futures Markets: Evidence from the Sydney Futures Exchange' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
