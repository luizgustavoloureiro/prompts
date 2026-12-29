# PD - application-big-data-stock-market-based-capital-asset (2022)

Paper: https://doi.org/10.54097/hbem.v1i.2581

Paper claim (abstract/summary, unproven until replicated): This text aims to discuss the application value of the capital asset pricing model in real life. In this case, the stock price performance of Exxon Mobil and ConocoPhillips from September 2019 to June 2022 was analyzed by calculating the expected earnings of the two stocks and comparing the expected value to the real value. The outcome turns out that the calculated value showed a big deviation, which leads to the conclusion that the CAPM model theoretically can predict the expected earnings of stocks. However, this can be obtained from our calculation results, but affect the stock price factors, war, national economic conditions, macro policy, and so on, it requires a long time of large deviation to make this conclusion confidence, so the CAPM model cannot predict the expected earnings of stocks in the short term

Prompt: Build and evaluate 'Application of Big Data in Stock Market based on Capital Asset Pricing Model' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
