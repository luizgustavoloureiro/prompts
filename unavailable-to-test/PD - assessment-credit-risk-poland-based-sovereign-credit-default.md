# PD - assessment-credit-risk-poland-based-sovereign-credit-default (2021)

Paper: https://doi.org/10.12775/eip.2021.030

Paper claim (abstract/summary, unproven until replicated): Motivation: SCDS contracts, based on treasury bonds, are used to assess credit risk. Observation of changes in these instruments provides information on the current economic situation of individual countries. By correlating them with the economic assessment of individual countries, SCDS indicate the risk level of bankruptcy of a given country and thus play an informative role on the global financial market. Aim: The objective of the study is to investigate the impact of the Covid-19 pandemic on the level of credit risk in Poland. This aim will be achieved by determining the level and the dynamics of changes of SCDS spreads, and by identifying the determinants of changes in the level of SCDS spreads before and after the pandemic. The study hypothesises that as a result of the supply and demand shocks caused by the outbreak of the Covid-19, the level of Polish SCDS spreads increased due to

Prompt: Build and evaluate 'Assessment of the credit risk of Poland based on sovereign credit default swap spreads during the Covid-19 pandemic' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
