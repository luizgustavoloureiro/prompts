# PD - testing-nonlinear-dependence-credit-default-swap-market (2011)

Paper: https://doi.org/10.1155/2011/708704

Paper claim (abstract/summary, unproven until replicated): The objective of this paper is to test for nonlinear dependence in the GARCH residuals of a number of asset classes using nonlinear dynamic tools. The equity and bond market samples appear to be independent once GARCH has been applied, but evidence of nonlinear dependence in the CDS GARCH residuals is found. The sensitivity of this result is analysed by changing the specifications of the GARCH model, and the robustness of the result is verified by applying additional tests of nonlinearity. Evidence of nonlinear dependence in the GARCH residuals of CDS contracts has implications for the accurate modeling of the marginal distribution of the CDS market, for pricing of CDS contracts, for estimating risk neutral default probabilities in the bond market, as well as for bond market hedging strategies.

Prompt: Build and evaluate 'Testing for Nonlinear Dependence in the Credit Default Swap Market' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
