# PD - pricing-asian-options-based-time-changed-mixed-fractional (2026)

Paper: https://doi.org/10.1017/s1446181126100352

Paper claim (abstract/summary, unproven until replicated): In this paper, the pricing problem of geometric average Asian options under the Vasicek interest rate based on a time-changed mixed fractional Brownian motion is considered. A stochastic process similar to the renewal process is applied to characterize the constant periodicity of the financial asset price in emerging financial markets. The time-changed mixed fractional Brownian motion model $M_{\alpha ,H}(t) = aB(T_\alpha (t)) + bB_H(T_\alpha (t))$ is introduced to describe the underlying asset process of Asian options. When the Hurst exponent satisfies certain conditions, the model is used to price options without arbitrage. By using the hedging and no-arbitrage principle, the partial differential equation satisfied by the price of an Asian option is given. The pricing formula of an Asian call and a put option, and the corresponding parity formula, are obtained, along with their explici

Prompt: Build and evaluate 'PRICING OF ASIAN OPTIONS BASED ON TIME-CHANGED MIXED FRACTIONAL BROWNIAN MOTION' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
