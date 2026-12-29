# PD - empirical-study-stock-price-returns-black-scholes-option (2023)

Paper: https://doi.org/10.22214/ijraset.2023.55479

Paper claim (abstract/summary, unproven until replicated): This study examined empirically the predictive ability of Black-Scholes Option pricing model in Nigerian Stock Market by testing whether there is any significant difference between the market (underlying) price of the stock and the theoretical prices. The data used for this study was Coca-Cola Stock prices from 2018 to 2022 obtained from http://www.investing.com and were analyzed using Statistical packages such as Microsoft Excel and Minitab to obtain the result. The results showed that there is a significant difference between the underlying and the theoretical price (Black-Scholes Option Pricing Model). Based on the findings of this study, we conclude that the Black- Scholes model is not accurate in its price predictive ability on the Coca-Cola Stock prices over the years under study.

Prompt: Build and evaluate 'An Empirical Study of Stock Price Returns Using Black-Scholes Option Pricing Model' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
