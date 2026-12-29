# PD - pengaruh-good-corporate-governance-stock-return-financial-performance (2025)

Paper: https://doi.org/10.31539/jomb.v7i2.14696

Paper claim (abstract/summary, unproven until replicated): The purpose of this study is to examine and analyze the impact of good corporate governance, stock return, financial performance, debt level, and earnings per share on firm value. The dependent variable in this study is firm value, which represents investors' assessment of a company's success level. The independent variables in this study are good corporate governance, stock return, financial performance, debt level, and earnings per share. The subjects of this study are companies listed in the LQ45 index on the Indonesia Stock Exchange (IDX) during the period of 2019-2023. The method used in this study is multiple linear regression. The results of this study show that good corporate governance and financial performance have a positive effect on firm value, while earnings per share have a negative effect on firm value. However, stock return and debt level do not influence firm value. Key

Prompt: Build and evaluate 'Pengaruh Good Corporate Governance, Stock Return, Financial Performance, Debt Level, dan Earnings Per Share terhadap Firm Value' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
