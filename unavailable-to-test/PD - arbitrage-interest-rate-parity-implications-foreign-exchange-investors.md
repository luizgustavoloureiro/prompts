# PD - arbitrage-interest-rate-parity-implications-foreign-exchange-investors (2025)

Paper: https://doi.org/10.34152/fe.20.1.86-97

Paper claim (abstract/summary, unproven until replicated): Globalization has an impact on the development of international trade, which can increase market share. In addition, in foreign exchange trading, currency is not just a transaction tool but also a commodity traded in the foreign exchange market. The study aims to analyze arbitrage and interest rate parity on its implications for foreign exchange investors and speculators. Secondary data used in the study were obtained from books, national and international edited journals, news, and working papers conducted by a literature review. It is found that unstable economic conditions, increased inflation, and speculators can increase the volatility of exchange rate imbalances in the foreign exchange market. exchange rate differences can be utilized by arbitrageurs and will naturally move towards efficiency. However, the enactment of purchasing power parity implies indifferent behavior to invest 

Prompt: Build and evaluate 'ARBITRAGE AND INTEREST RATE PARITY: IMPLICATIONS FOR FOREIGN EXCHANGE INVESTORS AND SPECULATORS' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
