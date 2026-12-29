# PD - information-environment-systematic-volatility-stock-return-synchronici (2026)

Paper: https://doi.org/10.1111/irfi.70063

Paper claim (abstract/summary, unproven until replicated): In this paper, we first develop a theoretical model to demonstrate that systematic volatility—and thus stock price synchronicity, as measured by R 2 in an asset pricing model—decreases with enhanced corporate disclosures in the market. We show that if investors can infer a firm's future performance from noisy signals in the market, systematic volatility, and consequently stock price synchronicity, will decline as earnings news helps resolve market‐wide uncertainty. We empirically test this prediction by comparing R 2 values during earnings announcement seasons with those during non‐announcement seasons and find significantly lower R 2 values in the earnings season. Furthermore, we show that the decline in stock price synchronicity is driven primarily by a reduction in systematic volatility rather than by an increase in idiosyncratic volatility. We also find that the drop in synchronicity

Prompt: Build and evaluate 'Information Environment, Systematic Volatility, and Stock Return Synchronicity' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
