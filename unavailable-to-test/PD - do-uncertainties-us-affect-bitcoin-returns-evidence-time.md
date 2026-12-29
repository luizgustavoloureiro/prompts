# PD - do-uncertainties-us-affect-bitcoin-returns-evidence-time (2025)

Paper: https://doi.org/10.1007/s10614-024-10842-8

Paper claim (abstract/summary, unproven until replicated): The study attempts to add to the existing literature on the relationship between uncertainties and Bitcoin by determining the direction of the relationship between Economic Policy Uncertainty (EPU), Geopolitical Risk (GPR), Political Risk (PR) and Bitcoin returns. This is to ascertain if Bitcoin hedges and is a safe haven asset against uncertainties. We employed the use of Ordinary Least Square (OLS), Autoregressive Distributive Lag (ARDL) and Quantile Regression (QR) to achieve the research objective. Having discovered the existence of structural breaks after conducting the Zivot-Andrews unit root for structural breaks, the analysis was divided into full sample period, first sub-period and the second sub-period. Findings show that EPU, GPR and PR hedge and play the role of safe haven against uncertainties in the United States (US). We found that EPU exerts positive influence against Bit

Prompt: Build and evaluate 'Do Uncertainties in US Affect Bitcoin Returns? Evidence from Time Series Analysis' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
