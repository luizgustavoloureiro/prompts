# PD - two-phase-framework-cryptocurrency-portfolio-construction-under-deep (2026)

Paper: https://doi.org/10.1007/s10614-026-11477-7

Paper claim (abstract/summary, unproven until replicated): Investment decision-making is a challenging problem in financial engineering, particularly when investors are presented with multiple investment options. The decision paths become more complex in the space of digital assets, where investors are faced with a huge number of assets to select from, before even deriving optimal allocations. Within virtual space, the market for cryptocurrencies is gaining traction among investors, especially due to its potential for substantial returns and diversification. However, the market for cryptocurrencies presents unique challenges due to its inherent volatility and uncertainty, underscoring the need for a robust and structured investment framework to guide decision-making. Noting this gap in the literature on cryptocurrency investment, we introduce an innovative two-phase framework for cryptocurrency portfolio construction, designed to address the com

Prompt: Build and evaluate 'A Two-Phase Framework for Cryptocurrency Portfolio Construction Under Deep Uncertainty: A Hybrid Approach Based on RR-DEA and Robust Optimization' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
