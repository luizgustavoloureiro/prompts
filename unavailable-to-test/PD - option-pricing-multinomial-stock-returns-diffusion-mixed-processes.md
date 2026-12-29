# PD - option-pricing-multinomial-stock-returns-diffusion-mixed-processes (1993)

Paper: https://doi.org/10.1111/j.1936-4490.1993.tb00015.x

Paper claim (abstract/summary, unproven until replicated): This paper examines the behaviour of option pricing bounds in discrete time when the number of periods tends to infinity, while the length of each period tends to zero. The single‐period stock return distribution is a general multinomial process, constructed in such a way that the limiting return distribution is either a lognormal diffusion, or a mixture of diffusion and jump components. It is first shown that in the diffusion case, both upper and lower bounds converge to the single Black‐Scholes option price, thus generalizing binomial option pricing to any multinomial process under incomplete markets. For the mixed process, however, both bounds remain distinct at the limit, containing the Merton price between them. Further, the width of the bounds in such a case depends on the average return to the stock. Résumé Cette étude examine le comportement des bornes du prix des options en temp

Prompt: Build and evaluate 'Option Pricing for Multinomial Stock Returns in Diffusion and Mixed Processes' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
