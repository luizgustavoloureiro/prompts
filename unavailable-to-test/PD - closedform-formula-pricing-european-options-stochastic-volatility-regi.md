# PD - closedform-formula-pricing-european-options-stochastic-volatility-regi (2025)

Paper: https://doi.org/10.1002/fut.22573

Paper claim (abstract/summary, unproven until replicated): We consider European option pricing when the volatility of the underlying stock is stochastic and affected by economic cycles. We further assume that market liquidity risks have a significant impact on the price of the stock that is not negligible, and stock prices should be adjusted according to a liquidity discounting factor. For the purpose of option pricing, we transform the established model dynamics under the physical measure into those under a risk‐neutral measure, which forms a foundation in the subsequent closed‐form derivation of the characteristic function. An analytical option pricing formula is then obtained, and numerical tests together with sensitivity analysis are also performed. Through an empirical analysis, we demonstrate that our model, which incorporates stochastic liquidity, significantly outperforms the version with constant liquidity.

Prompt: Build and evaluate 'A Closed‐Form Formula for Pricing European Options With Stochastic Volatility, Regime Switching, and Stochastic Market Liquidity' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
