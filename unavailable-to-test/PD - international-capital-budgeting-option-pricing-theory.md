# PD - international-capital-budgeting-option-pricing-theory (1994)

Paper: https://doi.org/10.1108/eb018483

Paper claim (abstract/summary, unproven until replicated): Typically, international capital budgeting is carried out using the adjusted net present value (NPV) approach. In this article, we present an alternate method for valuing international investments; one that is based on the option pricing theory developed by Black and Scholes (1973). We show that when (a) the decision being valued involves an irreversible investment, (b) the investment decision can be postponed, and (c) uncertainty is resolved gradually over time, using the option pricing approach may be more appropriate than the NPV approach. Applying the traditional NPV approach to value investments such as the decision to enter a new market, expand production, suspend operations temporarily or liquidate operations, may lead one to underestimate their value. This is because the naive NPV criteria is a static valuation method that ignores a firm's flexibility to postpone projects, to aba

Prompt: Build and evaluate 'International Capital Budgeting Using Option Pricing Theory' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
