# PD - currency-options-implied-interest-rates-inflation-targeting (2019)

Paper: https://doi.org/10.5539/ijef.v11n2p119

Paper claim (abstract/summary, unproven until replicated): The currency option price is a powerful tool used regularly to determine market expectations on volatility in currencies using the implied volatility measure. This research tests and analyzes whether similar inferences can be made regarding interest rate and inflation expectations. Using historical options data, we derive and analyze implied interest rates during non-inflation targeting (non-IT) and inflation targeting (IT) periods for Australia, Canada, and the United Kingdom. We compare the results to a control group of countries that had not yet adopted inflation targeting during the period under study: Germany, Japan and Switzerland. Our results show that options prices can provide insights on market expectations on interest rates, that the adoption of inflation targeting strengthens the relationship between market expectations and inflation, and that shocks in interest rates and inf

Prompt: Build and evaluate 'Currency Options, Implied Interest Rates and Inflation Targeting' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
