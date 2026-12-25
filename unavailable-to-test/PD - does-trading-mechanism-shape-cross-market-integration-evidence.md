# PD - does-trading-mechanism-shape-cross-market-integration-evidence (2025)

Paper: https://doi.org/10.1108/jefas-11-2023-0262

Paper claim (abstract/summary, unproven until replicated): Purpose This study investigates the influence of trading mechanisms on cross-market integration between stocks and corporate bonds on the Tel Aviv Stock Exchange (TASE) during the COVID-19 crisis. Unlike the worldwide practice of trading corporate bonds on an over-the-counter ( OTC ) market, TASE uses a limit-order-book (LOB) for both stocks and bonds, potentially creating unique volatility dynamics through direct information spillover. We analyze the volatility dynamics and spillover effects between TASE’s stock and corporate bond markets. Design/methodology/approach We employ an exponential general autoregressive conditional heteroskedastic (EGARCH)(1,1) model to assess the impact of stock market fear, measured by implied volatility, on Tel-Bond 20 Index returns and volatility. A bivariate diagonal Baba-Engle-Kraft-Kroner (BEKK) model is also applied to capture time-series integration 

Prompt: Build and evaluate 'Does trading mechanism shape cross-market integration? Evidence from stocks and corporate bonds on the Tel Aviv Stock Exchange' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
