# PD - bayesian-analysis-time-varying-interactions-between-stock-returns (2021)

Paper: https://doi.org/10.1186/s40854-021-00267-9

Paper claim (abstract/summary, unproven until replicated): This study discusses the trading behavior of foreign investors with respect to economic uncertainty in the South Korean stock market from a time-varying perspective. We employ a news-based measure of economic uncertainty along with the model of time-varying parameter vector autoregression with stochastic volatility. The empirical analysis reveals several new findings about foreign investors’ trading behaviors. First, we find evidence that positive feedback trading often appears during periods of high economic uncertainty, whereas negative feedback trading is exclusively observable during periods of low economic uncertainty. Second, the foreign investors’ feedback trading appears mostly to be well-timed and often leads the time-varying economic uncertainty except in periods of global crises. Third, lagged negative (positive) response of net flows to economic uncertainty is found to be cou

Prompt: Build and evaluate 'Bayesian analysis of time-varying interactions between stock returns and foreign equity flows' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
