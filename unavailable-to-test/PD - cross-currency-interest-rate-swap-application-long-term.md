# PD - cross-currency-interest-rate-swap-application-long-term (2020)

Paper: https://doi.org/10.17951/h.2020.54.2.113-124

Paper claim (abstract/summary, unproven until replicated): Effective currency risk management using various derivatives is particularly important under increased market volatility. The risk is relatively higher for longer than shorter time frames. This study highlights the implementation of selected instruments for long-term hedging. It presents the application of cross-currency interest rate swap as a currency risk hedging tool used by Polish exporters, mainly manufacturers generating their revenues mostly abroad (in euro area), exposed to negative exchange rate fluctuations. The paper covers issues related to the pricing, market risk estimation and collateral required in the OTC market, as well as undertakes a sensitivity analysis in search for exchange rates at which margin call occurs. There is a comparative analysis and back test simulation conducted using market data from exchange and money markets. The study emphasized that the analyzed i

Prompt: Build and evaluate 'Cross-Currency Interest Rate Swap Application in the Long-Term Currency Risk Management' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
