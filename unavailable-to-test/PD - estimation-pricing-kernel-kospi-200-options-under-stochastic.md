# PD - estimation-pricing-kernel-kospi-200-options-under-stochastic (2007)

Paper: https://doi.org/10.1108/jdqs-01-2007-b0005

Paper claim (abstract/summary, unproven until replicated): In this paper we make an analysis of KOSPI 200 index options listed in Korea Stock and Futures Exchange whose trading volume is world best these days. We adopt the stochastic volatility model suggested by Heston (1993) for the dynamics of the underlying asset and use EMM to estimate the parameters of option pricing kernel. The SNP distribution of the implied volatility contains AR (2) and ARCH effects, and the skewness of the distribution is much higher than normal distribution. The distribution has thinner left tail and fatter right tail than normal distribution, which is opposite to the case of S&P 500 options market. The result of estimation shows that Implied volatility series of KOSPI 200 options have weak mean reverting property and are almost nonstationary. The correlation coefficient between the implied volatility and returns is estimated to have negligible negative number. These

Prompt: Build and evaluate 'The Estimation of Pricing Kernel of KOSPI 200 Options Under Stochastic Volatility' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
