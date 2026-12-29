# PD - model-comparative-cross-regime-analysis-modelling-forecasting-zimbabwe (2024)

Paper: https://doi.org/10.51244/ijrsi.2024.1105047

Paper claim (abstract/summary, unproven until replicated): In order to account for the uncertainty underlying financial asset investments, volatility is crucial. Because of this, politicians, mutual fund managers, individual and institutional investors, and regulators of the financial industry are worried about volatility. In the context of the Zimbabwean stock market, this study aims to investigate how well three econometric models ARCH, GARCH, and EGARCH compare in terms of modelling and volatility predictions. The symmetry impact was estimated using the GARCH and ARCH models, while the asymmetric effect was captured by the EGARCH model, the third model. In light of this, this study employed daily averages for the mining and industrial indices over the period of 16 April 2012 to March 2024. This country was regarded in the literature for stock market volatility modelling and forecasting as efficient and having no volatility. The findings indic

Prompt: Build and evaluate 'A Model on a Comparative Cross-Regime Analysis on Modelling and Forecasting of the Zimbabwe Stock Market Volatility Using ARCH (1), GARCH (1,1) and EGARCH (1,2) as the Extension to Account for Leverage Effects from April 2012 to April 2024' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
