# PD - simulation-model-pricing-spread-credit-default-swap-application (2018)

Paper: https://doi.org/10.18311/sdmimd/2018/20024

Paper claim (abstract/summary, unproven until replicated): This paper explores pricing the contract of a Credit Default Swap (CDS) using a simulation model. It attempts to determine the spread value which is a periodic payment to be made by the protection buyer. It also helps in identifying the factors that should be taken into account to determine the true value of the payment which would hedge the risk in case of a credit event by the issuer of the underlying asset. The paper uses the Hull and White pricing model for creating the simulation model. This model is then applied to analyse CDSs of countries having different credit ratings. The paper using the model analyses the actual and estimated spread of the different countries and discusses the possible reasons for the same.

Prompt: Build and evaluate 'A Simulation Model for Pricing the Spread in a Credit Default Swap: Application and Analysis #' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
