# PD - bank-funding-risks-risk-aversion-choice-futures-hedging (1985)

Paper: https://doi.org/10.1111/j.1540-6261.1985.tb04947.x

Paper claim (abstract/summary, unproven until replicated): Currently, theories of financial futures hedging are based on either a portfolio‐choice approach or a duration approach. This article presents an alternative: a firm‐theoretic model of bank behavior with financial futures. Assuming the bank is uncertain about cash CD interest rates and the quantity of CDs it needs in the future, expressions for the optimal futures hedge are derived under constant absolute risk aversion and constant relative risk aversion. The performance of these two strategies is estimated from 1981–1983 using either the recently developed CD futures contract or the T‐Bill futures contract. These results are also compared with the performance of a portfolio‐choice strategy and a routine hedging strategy. The analysis indicates that the CD futures market can serve a hedging purpose that is not served by the previously established T‐Bill futures market.

Prompt: Build and evaluate 'Bank Funding Risks, Risk Aversion, and the Choice of Futures Hedging Instrument' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
