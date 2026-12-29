# PD - breadth-ownership-cross-section-corporate-bond-returns (2023)

Paper: https://doi.org/10.1287/mnsc.2023.4950

Paper claim (abstract/summary, unproven until replicated): Using breadth of corporate bond fund ownership to proxy for the combination of short-sale constraints and divergence of opinions in the corporate bond market, this paper investigates whether and to what extent Miller’s overpricing theory holds for corporate bonds. Consistent with the theory, we document a significant and positive relation between changes in breadth and the cross-section of future corporate bond returns. Because of the bounded upside of debt, the ability of changes in breadth to predict returns appears to be less pronounced for corporate bonds relative to stocks. Furthermore, this predictability is stronger among bonds with higher credit risk, indicating that the effect of short-sale constraints and divergence of opinions on bond mispricing tends to be larger for riskier bonds with more upside potential and, thus, more scope for overvaluation. This paper was accepted by L

Prompt: Build and evaluate 'Breadth of Ownership and the Cross-Section of Corporate Bond Returns' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
