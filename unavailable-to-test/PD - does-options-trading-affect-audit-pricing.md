# PD - does-options-trading-affect-audit-pricing (2024)

Paper: https://doi.org/10.1111/jbfa.12821

Paper claim (abstract/summary, unproven until replicated): We examine the impact of options trading on audit pricing for a sample of US firms over the period from 2004 to 2021. We find that options trading is significantly and negatively related to audit fees, indicating that firms characterized by higher options trading incur lower audit fees. Auditors spend a lower number of days auditing firms with higher options trading and firms with higher options trading experience lower probabilities of lawsuits, and misstatements, and lower likelihood of material weaknesses and auditor opinion on internal controls. The impact of options trading on audit fees is stronger when the auditor is located further away from the audited firm, for firms with non‐specialized auditors, higher information asymmetry problems, poorer earnings and lower governance quality. Overall, our findings underscore the significance of options trading in improving a firm's informa

Prompt: Build and evaluate 'Does options trading affect audit pricing?' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
