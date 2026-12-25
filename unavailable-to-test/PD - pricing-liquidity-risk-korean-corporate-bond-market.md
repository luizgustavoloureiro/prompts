# PD - pricing-liquidity-risk-korean-corporate-bond-market (2023)

Paper: https://doi.org/10.1111/ajfs.12421

Paper claim (abstract/summary, unproven until replicated): This study investigates the pricing of liquidity risk in the Korean corporate bond market. We use three different liquidity factors — namely, aggregate market liquidity, liquidity innovation, and predicted liquidity. The empirical results show that, while a liquidity premium exists in the Korean corporate bond market when measured by the market liquidity factor, a liquidity discount occurs when measured by the predicted liquidity factor. Drawing on prior studies, we further describe that the lower (higher) returns for portfolios with a high sensitivity to unexpected liquidity shocks may be attributable to the infrequent (frequent) trading of AAA(A)‐rated bonds in the Korean market. Finally, our findings suggest that while a liquidity premium exists in expectation, investors are penalized for taking predicted liquidity risks in the Korean corporate bond market.

Prompt: Build and evaluate 'Pricing Liquidity Risk in the Korean Corporate Bond Market*' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
