# PD - assessing-intangible-costs-benefits-systems-decision-option-pricing (1991)

Paper: https://doi.org/10.2308/jis-9701220089

Paper claim (abstract/summary, unproven until replicated): This paper views the managerial flexibilities built into an information systems investment as call and put options and derives insights about the intangible costs and benefits in the systems decision. The basic promise is that managerial actions can substantially enhance the value of a systems investment by maximizing its payoffs and minimizing its losses. These actions are analogous to management's exercising the various options built into the investment. It is crucial, therefore, that the investment decision deliberately creates as many of these options as allowed by the cost constraints. Four types of options are identified and discussed: defer, expand, downsize, and redeploy. The implications of these options for the systems decision are derived via option pricing theory, with special attention given to the role of intangible costs and benefits that seldom enter into traditional econ

Prompt: Build and evaluate 'Assessing Intangible Costs and Benefits in the Systems Decision Via Option Pricing Theory.' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
