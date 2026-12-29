# PD - underwriting-assistance-australian-wheat-industry-application-option-p (1990)

Paper: https://doi.org/10.1111/j.1467-8489.1990.tb00496.x

Paper claim (abstract/summary, unproven until replicated): For the ten crop seasons 1979‐80 to 1988‐89, returns to producers in the Australian wheat industry were underwritten by a government‐guaranteed price floor. Similar schemes operate in other rural industries (dairy, apples and pears, dried fruits). Although the underwriting provisions have only been triggered once (in the 1986‐87 season), the provision of this scheme has acted to reduce the risk normally associated with returns to producers of wheat in all years of its operation. This reduction in risk has been granted free‐of‐charge by the Commonwealth Government. The guaranteed price can be viewed as a put option taken out by the Government on behalf of growers — it gives growers the option to sell to the Australian Wheat Board at this floor price. The aim of this paper is to apply to this underwriting arrangement the Black‐Scholes formula for valuing options, in order to estimate the c

Prompt: Build and evaluate 'UNDERWRITING ASSISTANCE TO THE AUSTRALIAN WHEAT INDUSTRY — AN APPLICATION OF OPTION PRICING THEORY' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
