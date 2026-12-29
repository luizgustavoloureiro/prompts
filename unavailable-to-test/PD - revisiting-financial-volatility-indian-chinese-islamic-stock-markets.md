# PD - revisiting-financial-volatility-indian-chinese-islamic-stock-markets (2026)

Paper: https://doi.org/10.1177/00194662251410135

Paper claim (abstract/summary, unproven until replicated): This study investigates the influence of macroeconomic variables on the volatility of Islamic stock indices in India (Nifty 50 Shariah) and China (FTSE Shariah China) using the generalised autoregressive conditional heteroskedasticity–mixed data sampling (GARCH–MIDAS) model. We analyse monthly data from July 2010 to December 2023, focusing on the impact of inflation (consumer price index [CPI]) and short-term interest rates (91-day T-bill rate for India and the interbank rate for China) on the long-term volatility component. Utilising the GARCH–MIDAS model, this research seeks to identify how macroeconomic variables affect the instability of Islamic stock indices within India’s Nifty 50 Shariah and China’s FTSE Shariah China. We examine monthly data between July 2010 and December 2023, focusing on the effect of inflation (CPI) and short-term interest rates (91-day T-bill rate for India a

Prompt: Build and evaluate 'Revisiting Financial Volatility in the Indian and Chinese Islamic Stock Markets: A GARCH–MIDAS Approach' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
