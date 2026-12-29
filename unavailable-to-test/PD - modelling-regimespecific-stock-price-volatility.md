# PD - modelling-regimespecific-stock-price-volatility (2009)

Paper: https://doi.org/10.1111/j.1468-0084.2009.00563.x

Paper claim (abstract/summary, unproven until replicated): Single‐state generalized autoregressive conditional heteroscedasticity (GARCH) models identify only one mechanism governing the response of volatility to market shocks, and the conditional higher moments are constant, unless modelled explicitly. So they neither capture state‐dependent behaviour of volatility nor explain why the equity index skew persists into long‐dated options. Markov switching (MS) GARCH models specify several volatility states with endogenous conditional skewness and kurtosis; of these the simplest to estimate is normal mixture (NM) GARCH, which has constant state probabilities. We introduce a state‐dependent leverage effect to NM‐GARCH and thereby explain the observed characteristics of equity index returns and implied volatility skews, without resorting to time‐varying volatility risk premia. An empirical study on European equity indices identifies two‐state asymmet

Prompt: Build and evaluate 'Modelling Regime‐Specific Stock Price Volatility*' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
