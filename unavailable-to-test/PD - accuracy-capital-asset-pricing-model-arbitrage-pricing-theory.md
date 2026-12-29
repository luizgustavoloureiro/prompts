# PD - accuracy-capital-asset-pricing-model-arbitrage-pricing-theory (2023)

Paper: https://doi.org/10.59670/jns.v33i.801

Paper claim (abstract/summary, unproven until replicated): The process of predicting the stock return is considered the main challenge confronting the financial analyst and the investment decision-maker in particular. The objective of the study aims at testing the ability of both CAPM model and APT theory in predicting the stock return. The study investigated a sample of 10 banks listed in the Iraq Stock Exchange for the period (2012-2021). A variety of appropriate statistical and financial means and tools were employed. The study results in many conclusions including the rejection of the study hypotheses and the acceptance of alternative hypotheses based on the analytical results, and then there is a difference in the required rate of return calculated according to each of CAPM model and APT theory as well as the actual return.

Prompt: Build and evaluate 'Accuracy of Capital Asset Pricing Model and Arbitrage Pricing Theory in Predicting Stock Return' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
