# PD - pricing-bonds-bond-options-default-risk (1998)

Paper: https://doi.org/10.1111/1468-036x.00065

Paper claim (abstract/summary, unproven until replicated): The pricing of bonds and bond options with default risk is analysed in the general equilibrium model of Cox, Ingersoll, and Ross (1985). This model is extended by means of an additional parameter in order to deal with financial and credit risk simultaneously. The estimation of such a parameter, which can be considered as the market equivalent of an agencies' bond rating, allows to extract from current quotes the market perceptions of firm's credit risk. The general pricing model for defaultable zero‐coupon bond is first derived in a simple discrete‐time setting and then in continuous‐time. The availability of an integrated model allows for the pricing of default‐free options written on defaultable bonds and of vulnerable options written either on default‐free bonds or defaultable bonds. A comparison between our results and those given by Jarrow and Turnbull (1995) is also presented.

Prompt: Build and evaluate 'Pricing Bonds and Bond Options with Default Risk' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
