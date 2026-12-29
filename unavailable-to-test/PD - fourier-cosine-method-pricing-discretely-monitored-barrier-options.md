# PD - fourier-cosine-method-pricing-discretely-monitored-barrier-options (2020)

Paper: https://doi.org/10.1155/2020/4613536

Paper claim (abstract/summary, unproven until replicated): In this paper, the valuation of the discrete barrier options on the condition that the underlying asset price process follows the GARCH volatility and double exponential jump is studied. We derived an analytical approximation of the characteristic function for the underlying log-asset price. Then, a quasianalytical approximate formula of the price of the discrete barrier option is obtained based the on Fourier-cosine method. Numerical examples show that the Fourier-cosine method is fast and efficient for pricing discrete barrier options compared with the Monte Carlo simulation method. Finally, the influences of some important parameters on the prices of discrete barrier options are studied to further illustrate the rationality of the model.

Prompt: Build and evaluate 'A Fourier-Cosine Method for Pricing Discretely Monitored Barrier Options under Stochastic Volatility and Double Exponential Jump' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
