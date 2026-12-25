# PD - noise-trading-stock-market-bubbles-what-derivatives-market (2020)

Paper: https://doi.org/10.1108/mf-01-2019-0052

Paper claim (abstract/summary, unproven until replicated): Purpose The authors examine the relation between noise trading in equity markets and stochastic volatility by estimating a two-factor jump diffusion model. Their analysis shows that contemporaneous price deviations in the derivatives market are statistically significant in explaining movements in index futures prices and option-market volatility measures. Design/methodology/approach To understand the impact noise may have in the S&P 500 derivatives market, the authors first measure and evaluate the influence noise exerts on futures prices and then investigate its influence on option volatility. Findings In the period from 1996 to 2003, this study finds significant changes in the volatility and mean reversion in the noise level and a significant increase in its relation to implied volatility in option prices. The results are consistent with a bubble in technology stocks that occurred with

Prompt: Build and evaluate 'Noise trading and stock market bubbles: what the derivatives market is telling us' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
