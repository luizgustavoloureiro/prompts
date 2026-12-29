# OB - market-access-liberalization-accounting-information-quality-trading-ac (2026)

Paper: https://doi.org/10.59543/jidmis.v3.1397

Paper claim (abstract/summary, unproven until replicated): This paper examines whether the Saudi Capital Market Authority's January 2026 abolition of the Qualified Foreign Investor (QFI) framework coincided with a measurable redistribution of trading activity across listed firms in Tadawul. Using official Saudi Exchange reports, we construct a near-population panel of 267 to 269 firms observed at annual, quarterly, monthly, and daily frequencies spanning 2025 and Q1 2026. The empirical design is framed as event-based evidence around a major market-access reform rather than as a clean natural experiment. We combine cross-sectional OLS, liquidity-sorted portfolio tests, quantile regression, event-window difference-style comparisons, placebo tests, and heterogeneity analyses to trace how activity and returns evolved around the reform window. Three findings organize the results. First, the strongest evidence concerns market activity rather than broa

Prompt: Build and evaluate 'Market Access Liberalization, Accounting Information Quality and Trading-Activity Reallocation in Tadawul: Evidence from the Abolition of the Qualified Foreign Investor Framework' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
