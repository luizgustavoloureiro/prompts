# PD - empirical-testing-fama-french-asset-pricing-model-indonesia (2024)

Paper: https://doi.org/10.31000/dmj.v8i1.10106

Paper claim (abstract/summary, unproven until replicated): The volatility of the Indonesian Stock Exchange (BEI) increased significantly during the Covid-19 pandemic period. In this period return predictability and price volatility in the stock index experienced a single structural break. There is concern among investors and academics that the asset pricing approach model that has been empirically accepted so far is unable to explain the return or excess return of an asset or investment during the Covid-19 pandemic period. This research tests the significance of the size (market capitalization), profitability, value (book-to-market), investment, and market risk premium (Rm-Rf) factors on the excess return of stock portfolios on the Indonesian Stock Exchange during the Covid-19 pandemic period. Existing studies show that the Covid-19 pandemic has affected investor sentiment, causing investors to panic and be pessimistic about their investments. I

Prompt: Build and evaluate 'EMPIRICAL TESTING OF FAMA-FRENCH ASSET PRICING MODEL IN INDONESIA STOCK EXCHANGE DURING COVID-19 PANDEMIC' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
