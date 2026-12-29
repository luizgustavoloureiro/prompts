# PD - integration-ward-clustering-capital-asset-pricing-model-stock (2026)

Paper: https://doi.org/10.47191/ijmcr/v14i11.09

Paper claim (abstract/summary, unproven until replicated): Stock investing aims to achieve optimal returns while keeping risk under control through proper diversification. This study integrates Ward’s hierarchical clustering and the Capital Asset Pricing Model (CAPM) to construct an optimal portfolio by grouping stocks based on similarities in financial performance. The clustering process utilizes financial ratios namely Earnings Per Share (EPS), Return on Assets (ROA), and Return on Equity (ROE) to identify stocks with homogeneous characteristics. This analysis uses data from companies consistently listed in the PEFINDO i-Grade Index during the period from April to November 2025. The optimal number of clusters was determined using the Silhouette Coefficient, resulting in four clusters. Representative stocks from each cluster were selected based on the highest expected return, resulting in ISAT, BRPT, DSSA, and INKP as the selected stocks. Portf

Prompt: Build and evaluate 'Integration of Ward Clustering and the Capital Asset Pricing Model in Stock Portofolio Construction on the PEFINDO I-Grade Index' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
