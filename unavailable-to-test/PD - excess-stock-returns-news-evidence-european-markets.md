# PD - excess-stock-returns-news-evidence-european-markets (1998)

Paper: https://doi.org/10.1111/1468-036x.00052

Paper claim (abstract/summary, unproven until replicated): This paper aims at decomposing the forecast error variance of excess returns in five major European stock markets into the variance of news about future excess returns, dividends and real interest rates. Special emphasis is given on the issue of stationarity and structural breaks in the unconditional mean of dividend yields and their implications for variance decompositions. Empirical results indicate that in some markets the dividend yield is subject to structural breaks in the mean. Evidence from Monte Carlo simulations suggests that this kind of structural breaks cause small‐sample bias in variance decompositions of a magnitude comparable to bias introduced by unit roots. Our results constitute a warning about return decompositions that, in particular, use variables in the forecasting equations that may be nonstationary or contain a structural break.

Prompt: Build and evaluate 'Excess stock returns and news: evidence from European markets' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
