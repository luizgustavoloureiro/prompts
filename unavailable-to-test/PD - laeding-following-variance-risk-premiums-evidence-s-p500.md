# PD - laeding-following-variance-risk-premiums-evidence-s-p500 (2014)

Paper: https://doi.org/10.1108/jdqs-01-2014-b0003

Paper claim (abstract/summary, unproven until replicated): This study aims to examine the return predictability of variance risk premium, which is defined as the difference between risk-neutral variance and expected realized variance, on KOSPI 200 index returns. Although extant literature shows that variance risk premium estimated from U.S. index options has a predictive power on underlying returns, little study has been conducted in KOSPI 200 index returns. In addition, there is no conclusion for the predictive power of variance risk premium in other financial markets. In this paper, we can find the predictive power of S&P500 variance risk premium on KOSPI200 index returns as well as on S&P500 index returns, but cannot find the predictive power of KOSPI200 variance risk premium on both indices. These results are consistent to Londono (2012) and Bollerslev et al. (2013). The poor performance of KOSPI200 variance risk premium is explained by the 

Prompt: Build and evaluate 'Laeding and Following Variance Risk Premiums: Evidence from S&P500 and KOSPI200 Options' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
