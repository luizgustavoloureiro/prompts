# PD - bank-interest-rate-risk-management (2019)

Paper: https://doi.org/10.1287/mnsc.2018.3125

Paper claim (abstract/summary, unproven until replicated): Empirically, bank equity value is decreasing in the interest rate. Yet (i) many banks do not hedge interest rate risk, and (ii) more than 50% of hedging banks use derivatives to increase exposure. I model a bank’s capital structure and show that these facts are consistent with optimal hedging under financial frictions. Novel predictions on the characteristics of banks taking long or short interest rate derivative positions are tested and supported by the data. Therefore, banks’ derivatives exposures are not necessarily evidence of excessive risk taking. More broadly, the results challenge the view that “hedging” and “speculative” positions can be identified from a positive comovement between derivatives payoffs and equity value. This paper was accepted by Gustavo Manso, finance.

Prompt: Build and evaluate 'Bank Interest Rate Risk Management' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
