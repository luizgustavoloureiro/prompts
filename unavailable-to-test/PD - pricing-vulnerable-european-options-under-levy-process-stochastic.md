# PD - pricing-vulnerable-european-options-under-levy-process-stochastic (2018)

Paper: https://doi.org/10.1155/2018/3402703

Paper claim (abstract/summary, unproven until replicated): This paper considers the pricing issue of vulnerable European option when the dynamics of the underlying asset value and counterparty’s asset value follow two correlated exponential Lévy processes with stochastic volatility, and the stochastic volatility is divided into the long-term and short-term volatility. A mean-reverting process is introduced to describe the common long-term volatility risk in underlying asset price and counterparty’s asset value. The short-term fluctuation of stochastic volatility is governed by a mean-reverting process. Based on the proposed model, the joint moment generating function of underlying log-asset price and counterparty’s log-asset value is explicitly derived. We derive a closed-form solution for the vulnerable European option price by using the Fourier inversion formula for distribution functions. Finally, numerical simulations are provided to illustr

Prompt: Build and evaluate 'Pricing Vulnerable European Options under Lévy Process with Stochastic Volatility' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
