# PD - architectural-hedging-capacity-preserving-strategic-optionality-ai-pro (2026)

Paper: https://doi.org/10.1108/sl-09-2026-0449

Paper claim (abstract/summary, unproven until replicated): Purpose Firms increasingly depend on a small number of external providers for artificial intelligence (AI) models, yet that dependence is not only imposed by supplier concentration; it can also be reproduced by a firm’s own technology-integration decisions. This paper aims to examine how provider-specific integration progressively erodes a firm’s ability to switch providers, and what company leadership can do about it. Design/methodology/approach This paper is conceptual. Using resource dependence theory as its base, it draws on transaction cost economics, modularity and real options reasoning, organisational routines theory, and the attention-based view to develop a mechanism and an organisational capability, formalised in four core propositions, a typology matrix and a remedy audit. Findings The paper develops integration drift, a reinforcing process in which locally rational integrati

Prompt: Build and evaluate 'Architectural hedging capacity: preserving strategic optionality in AI provider relationships' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
