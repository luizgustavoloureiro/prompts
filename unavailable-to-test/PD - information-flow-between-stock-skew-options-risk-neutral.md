# PD - information-flow-between-stock-skew-options-risk-neutral (2013)

Paper: https://doi.org/10.1108/jdqs-01-2013-b0004

Paper claim (abstract/summary, unproven until replicated): This paper investigates the effects of risk neutral distribution (RND) from option prices on the distribution of the underlying asset. More specifically, we focus on the third moment of distribution, called skewness, which contains important information predicting the jumps of stock index. The sample period covers from January 2002 to July 2006 with the closing price returns of KOSPI200 Index and the KOSPI200 options. The skewness of the risk neutral distribution is estimated from non-parametric method of Bakshi et al.(2003) and the parametric method of Corrado and Su (1996). When estimating the skewness of the underlying assets, we employ Chen et al.(2001) model and calculate the historical skewness from the1-month ahead return underlying asset. Using statistical methodology such as VAR (Vector Autoregressive model), Granger causality test, impulse response and variance decomposition mo

Prompt: Build and evaluate 'Information Flow between Stock Skew and Options Risk Neutral Skew: Evidence from KOSPI200 Options' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
