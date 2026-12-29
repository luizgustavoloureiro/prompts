# PD - volatility-dynamics-indian-stock-market-garch-approach-bse (2026)

Paper: https://doi.org/10.52711/2321-5763.2026.00052

Paper claim (abstract/summary, unproven until replicated): This study examines the volatility behaviour of major Bombay Stock Exchange (BSE) indices using the Generalized Autoregressive Conditional Heteroskedasticity (GARCH) model. The study focuses on four prominent market indices, namely BSE 30, BSE 100, BSE 200, and BSE 500, over the period from 2021 to 2026. Daily index returns were computed using logarithmic return methodology based on average opening, high, low, and closing prices. Descriptive statistical tools such as mean, standard deviation, skewness, and kurtosis were initially employed to understand the distributional characteristics of returns. Subsequently, the GARCH model was applied to capture volatility clustering, persistence, and mean reversion in the selected indices. The findings reveal that all indices exhibit positive average returns with varying degrees of volatility. Among the selected indices, BSE 500 generated comparati

Prompt: Build and evaluate 'Volatility Dynamics of the Indian Stock Market: A GARCH Approach to the BSE Index' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
