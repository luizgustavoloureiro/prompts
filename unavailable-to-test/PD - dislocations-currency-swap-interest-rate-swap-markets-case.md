# PD - dislocations-currency-swap-interest-rate-swap-markets-case (2014)

Paper: https://doi.org/10.1002/fut.21675

Paper claim (abstract/summary, unproven until replicated): This article empirically investigates the determinants of the deviations from fundamental levels of both the currency swap (CRS) and the interest rate swap (IRS) rates in Korea. This study also analyses the inter‐linkages between the swap and bond markets in Korea. To this end, a rolling VAR model is estimated incorporating the CRS rate, the IRS rate and the Korean Treasury bond (KTB) rate. It is found that hedging activities and risk factors are significant determinants of the deviations from fundamental levels of the IRS as well as the CRS rate in Korea. Moreover, the covered interest parity (CIP) deviation in the CRS market plays a role in explaining the deviation from the fundamental level of the IRS rate. There are contemporaneous links among the CRS rate, the IRS rate and the KTB rate, and a CRS rate shock significantly affects both the IRS and the KTB rates. © 2014 Wiley Periodica

Prompt: Build and evaluate 'Dislocations in the Currency Swap and Interest Rate Swap Markets: The Case of Korea' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
