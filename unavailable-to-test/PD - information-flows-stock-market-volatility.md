# PD - information-flows-stock-market-volatility (2018)

Paper: https://doi.org/10.1002/jae.2649

Paper claim (abstract/summary, unproven until replicated): Summary This study examines how news is distributed across stocks. A model is developed that categorizes a stock's latent news into normal and nonnormal news, and allows both types of news to be filtered through to other stocks. This is achieved by formulating a model that jointly incorporates a multivariate lognormal‐Poisson jump process (for nonnormal news) and a multivariate GARCH process (for normal news), in addition to a news (or shock) transmission mechanism that allows the shocks from both processes to impact intertemporally on all stocks in the system. The relationship between news and the expected volatility surface is explored and a unique news impact surface is derived that depends on time, news magnitude, and news type. We find that the effect of nonnormal news on volatility expectations typically builds up before dissipating, with the news transmission mechanism effectively

Prompt: Build and evaluate 'Information flows and stock market volatility' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
