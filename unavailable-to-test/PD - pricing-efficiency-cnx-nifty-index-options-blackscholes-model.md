# PD - pricing-efficiency-cnx-nifty-index-options-blackscholes-model (2016)

Paper: https://doi.org/10.1177/0973801015625390

Paper claim (abstract/summary, unproven until replicated): This article attempts to determine the method of volatility estimation that prices the CNX Nifty Index options closest to the theoretical price as computed by the Black–Scholes (1973) model. Volatility has been estimated using simple variance, implied volatility, volatility index and the asymmetrical exponential generalised auto-regressive conditional heteroskedasticity (EGARCH) (1,1) model with generalised error distribution innovations. The trend in mispricing has been studied using error estimates and non-parametric tests. Our findings indicate significant mispricing in CNX Nifty Index options. The results of our study will have major implications for investors who use options as part of their portfolios and corporates who use them for risk hedging. Our study is important, as there are only a few studies that examine the pricing efficiency of options with a focus on volatility modelli

Prompt: Build and evaluate 'Pricing Efficiency in CNX Nifty Index Options Using the Black–Scholes Model: A Comparative Study of Alternate Volatility Measures' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
