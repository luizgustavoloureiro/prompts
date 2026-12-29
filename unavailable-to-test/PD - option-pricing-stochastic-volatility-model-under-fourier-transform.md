# PD - option-pricing-stochastic-volatility-model-under-fourier-transform (2022)

Paper: https://doi.org/10.1142/s0218348x22400655

Paper claim (abstract/summary, unproven until replicated): The purposes are to solve the option pricing problem in financial derivatives and provide a practical basis for reducing the risk rate of the financial market. First, the classification of fractal theory and option pricing is outlined, the connotation of stochastic volatility is analyzed, and a stochastic volatility model is established. According to the Fourier transform and nonlinear differential equation, the pricing method in the volatility swap process and the pricing method of volatility derivatives are analyzed. Finally, the option pricing parameters are set, and the Origin 75 software is employed to visually analyze the mathematical results. The forward prices under stochastic volatility are compared monthly and weekly, and the resulted values are all close to 235. There is a gap between the forward prices of each month and each quarter, and the difference between the forward pri

Prompt: Build and evaluate 'OPTION PRICING USING STOCHASTIC VOLATILITY MODEL UNDER FOURIER TRANSFORM OF NONLINEAR DIFFERENTIAL EQUATION' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
