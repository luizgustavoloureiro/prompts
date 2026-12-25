# PD - investor-sentiment-stock-market-volatility-egyptian-exchange-garch (2026)

Paper: https://doi.org/10.19139/soic-2310-5070-4151

Paper claim (abstract/summary, unproven until replicated): This study empirically investigates the impact of investor sentiment on stock market volatility in the Egyptian Stock Exchange (EGX) over the period 2009–2025, using daily data from 22 non-financial firms listed on the EGX 30. A composite sentiment index (SMI) is constructed using Principal Component Analysis (PCA) as the primary aggregation method, with a simple average approach used for robustness, based on four market-based proxies: stock turnover ratio (STURN), money flow index (MFI), advancing-to-declining ratio (ADR), and relative strength index (RSI). We employ a GARCH(1,1) model with SMI in the conditional variance equation to capture volatility clustering and persistence, and we extend the analysis to an EGARCH(1,1) specification to test for asymmetric effects of positive versus negative sentiment. The transmuted normal distribution is implemented in the main empirical analysis 

Prompt: Build and evaluate 'Investor Sentiment and Stock Market Volatility in the Egyptian Exchange: A GARCH and EGARCH Analysis with Persistence and Asymmetry Checks (2009-2025)' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
