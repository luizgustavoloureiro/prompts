# PD - impact-stock-returns-volatility-credit-default-swap-rates (2005)

Paper: https://doi.org/10.1142/s0219024905003372

Paper claim (abstract/summary, unproven until replicated): The aim of this paper is to study the impact of stock returns volatility of reference entities on credit default swap rates using a new dataset from the Japanese market. The majority of empirical research suggests the inadequacy of multinormal distribution and then the failure of methods based on correlation for measuring the structure of dependency. Using a copula approach, we can model the different relationships that can exist in different ranges of behavior. We study the bivariate distributions of credit default swap rates and the measure of stock return volatility estimated with GARCH (1,1) and focus on one parameter Archimedean copula. Starting from the empirical rank correlation statistics (Kendall's tau and Spearman's rho), we estimate the parameter values of each copula function presented in our study. Then, we choose the appropriate Archimedean copula that better fit to our dat

Prompt: Build and evaluate 'THE IMPACT OF STOCK RETURNS VOLATILITY ON CREDIT DEFAULT SWAP RATES: A COPULA STUDY' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
