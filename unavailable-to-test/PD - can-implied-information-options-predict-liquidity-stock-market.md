# PD - can-implied-information-options-predict-liquidity-stock-market (2021)

Paper: https://doi.org/10.1155/2021/9059213

Paper claim (abstract/summary, unproven until replicated): Liquidity reflects the quality of the market. When the market is short of liquidity, it often causes investors’ trading difficulties and stock price volatility, expanding the investment risk. As a risk management tool, options attract more informed investors to trade because of their flexible design. To explore whether the implied information based on the formation of option price can predict the liquidity of stock market, we take SSE 50ETF options from February 9, 2015, to December 31, 2020, as the research sample. Based on the idea of data-driven approach, we extract the implied information contained in option price, including implied volatility, implied volatility spread, and variance risk premium. Through the regression analysis method, we examine the ability to predict the liquidity of the stock market. The results show that implied volatility spread has the strongest ability to pre

Prompt: Build and evaluate 'Can the Implied Information of Options Predict the Liquidity of Stock Market? A Data-Driven Research Based on SSE 50ETF Options' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
