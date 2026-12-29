# PD - analyzing-returns-energy-companies-listed-bist-capital-asset (2026)

Paper: https://doi.org/10.29106/fesa.1817109

Paper claim (abstract/summary, unproven until replicated): This study examines the monthly returns of thirteen companies with renewable energy investments on the Borsa Istanbul at the firm level between 2015 and 2024. The aim is to measure how stock returns are explained by market sentiment within a multi-factor structure. The scope encompasses the entire population and allows comparison of two sub-periods: 2020 to 2022 and 2022 to 2024. The method is based on the single-factor CAPM and multi-factor APT frameworks, with estimates made using the least squares method and Newey West robust standard errors. Diagnostic tests included F-statistics, adjusted R-squared, and Durbin Watson-Breusch-Pagan and Jarque Bera. Outliers were weighted between the first and ninety-ninth percentiles. The CAPM used the market proxy as the equal-weighted monthly sector return. The APT extracted principal components from the panel returns, and firm-based factorial regr

Prompt: Build and evaluate 'ANALYZING THE RETURNS OF ENERGY COMPANIES LISTED ON THE BIST WITH THE CAPITAL ASSET PRICING MODEL' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
