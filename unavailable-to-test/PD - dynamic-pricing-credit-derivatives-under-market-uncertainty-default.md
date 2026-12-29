# PD - dynamic-pricing-credit-derivatives-under-market-uncertainty-default (2026)

Paper: https://doi.org/10.54254/2754-1169/2026.ld37320

Paper claim (abstract/summary, unproven until replicated): The static pricing model of credit default swaps (CDS) may not reflect the actual changes in the market due to capital flows and geopolitical conflicts at present, and thus will have a large valuation error. This paper extends a simplified reduced-form model by adding a Knightian uncertainty index to a jump-diffusion model of the default intensity and then builds a CDS pricing model with dynamic evolution of default risk. No-arbitrage pricing is used to find the equilibrium CDS spread, and the transmission from Knightian uncertainty to default intensity, expected default losses and CDS spread is explained. Based on the above theoretical analysis, a higher level of uncertainty will lead to a higher long-run default intensity, an increased expected loss from default, and thus a wider CDS spread. As the analysis is theoretical, the results of the reduction in pricing errors by the model sho

Prompt: Build and evaluate 'Dynamic Pricing of Credit Derivatives under Market Uncertainty: A Default-Risk Adjustment Model' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
