# PD - literature-study-capital-asset-pricing-model (2023)

Paper: https://doi.org/10.54691/bcpbm.v40i.4375

Paper claim (abstract/summary, unproven until replicated): Capital Asset Pricing Model (CAPM) is an important theory in financial economics. It was based on Markowitz's Modern Asset Allocation Theory (MPT) and proposed by Sharpe. This model expresses the relationship between risk coefficient, asset return rate, and systematic risks by simple mathematical formulas. The model has four advantages, handling of risks when evaluating investment behavior, accuracy when estimating equity capital, relatively reliable and better than Weighted Average Cost of Capital (WACC) in investment evaluation. CAPM also has some weakness, consisting of variables and application in investment evaluation. There are three variables in CAPM model, risk-free rate of return, equity risk premium and beta. The weakness about application in investment evaluation shows that in beta of projects and firms are different, complex restructure and periods. The Arbitrage Pricing Theo

Prompt: Build and evaluate 'A Literature Study on the Capital Asset Pricing Model' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
