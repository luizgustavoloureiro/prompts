# PD - tests-foreign-exchange-risk-premium-expected-second-moments (1986)

Paper: https://doi.org/10.17016/ifdp.1986.290

Paper claim (abstract/summary, unproven until replicated): This paper applies a new method to investigate the foreign exchange risk premium. The method is new in the sense that it utilizes the time-varying second moment expectations implied by foreign currency option pricing. The vast empirical literature on the risk premium generally neglects the role of time-varying second moments, in spite of their importance in assessing risk-return tradeoffs. In fact, this importance is borne out in the data: time-varying expectations generate valuable new evidence regarding both unbiasedness in the forward rate and portfolio balance models. Moreover, the results suggest that previous tests which assume constant second moments involve serious misspecification errors. The results also highlight the unreliability of the portfolio balance effects of sterilized intervention, in spite of the quantitative importance of expected return differentials.

Prompt: Build and evaluate 'Tests of the Foreign Exchange Risk Premium Using the Expected Second Moments Implied by Option Pricing' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
