# PD - organizational-ai-adoption-financial-risk-monte-carlo-asset (2026)

Paper: https://doi.org/10.1108/emjb-12-2025-0513

Paper claim (abstract/summary, unproven until replicated): Purpose This study aims to examine whether organizational artificial intelligence (AI) adoption is associated with firms' exposure to systematic market risk, as captured by CAPM beta, and whether AI-oriented portfolio allocations exhibit economically meaningful characteristics. Rather than introducing AI as a new systematic risk factor, the study conceptualizes AI adoption as a firm-level organizational characteristic that influences exposure to the existing market factor. A further objective is to evaluate the statistical detectability of this relationship under realistic finite-sample conditions using a controlled Monte Carlo simulation framework. Design/methodology/approach A simulation-based research design is employed using a CAPM-consistent data-generating process for 50 firms observed over 60 months. Firm-level AI adoption scores influence market beta within a controlled Monte Car

Prompt: Build and evaluate 'Organizational AI adoption and financial risk: a Monte Carlo asset pricing framework and portfolio analysis' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
