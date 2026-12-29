# PD - macroeconomic-determinants-seasoned-equity-offering-decisions-nigeria (2026)

Paper: https://doi.org/10.20473/jeba.v36i12026.48-69

Paper claim (abstract/summary, unproven until replicated): Introduction: Nigerian firms operate under volatile macroeconomic conditions that complicate their financing choices. Existing studies largely overlooked the role of broader macroeconomic forces in firms’ financing behavior by focusing on firm-specifics. This study investigated how macroeconomic conditions impact the likelihood of seasoned equity offerings (SEOs) among firms in Nigeria. Methods: This study employed panel data on 40 firms listed on the Nigerian Exchange Group between 2010 and 2025, selected using stratified random sampling. A logit regression model was used to investigate the effects of unemployment, interest rates, foreign exchange, inflation, equity value traded, gross domestic product, price-earnings ratio, and credit to the private sector on SEOs. Results: The findings reveal that inflation has a negative, while interest rates have a positive, statistically significan

Prompt: Build and evaluate 'MACROECONOMIC DETERMINANTS OF SEASONED EQUITY OFFERING DECISIONS IN NIGERIA' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
