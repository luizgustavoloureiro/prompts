# PD - corporate-risk-management-multinational-corporations-financial-operati (1999)

Paper: https://doi.org/10.1023/a:1009778703889

Paper claim (abstract/summary, unproven until replicated): Under what conditions will a multinational corporation alter its operations to manage its risk exposure? We show that multinational firms will engage in operational hedging only when both exchange rate uncertainty and demand uncertainty are present. Operational hedging is less important for managing short-term exposures, since demand uncertainty is lower in the short term. Operational hedging is also less important for commodity-based firms, which face price but not quantity uncertainty. When the fixed costs of establishing a plant are low or the variability of the exchange rate is high, a firm may benefit from establishing plants in both the domestic and foreign location. Capacity allocated to the foreign location relative to the domestic location will increase when the variability of foreign demand increases relative to the variability of domestic demand or when the expected profit mar

Prompt: Build and evaluate 'Corporate Risk Management for Multinational Corporations: Financial and Operational Hedging Policies' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
