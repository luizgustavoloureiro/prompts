# PD - markov-chain-monte-carlo-method-estimating-implied-volatility (2018)

Paper: https://doi.org/10.5539/jmr.v10n6p108

Paper claim (abstract/summary, unproven until replicated): Using market covered European call option prices, the Independence Metropolis-Hastings Sampler algorithm for estimating Implied volatility in option pricing was proposed. This algorithm has an acceptance criteria which facilitate accurate approximation of this volatility from an independent path in the Black Scholes Model, from a set of finite data observation from the stock market. Assuming the underlying asset indeed follow the geometric brownian motion, inverted version of the Black Scholes model was used to approximate this Implied Volatility which was not directly seen in the real market: for which the BS model assumes the volatility to be a constant. Moreover, it is demonstrated that, the Implied Volatility from the options market tends to overstate or understate the actual expectation of the market. In addition, a 3-month market Covered European call option data, from 30 different

Prompt: Build and evaluate 'Markov Chain Monte Carlo Method for Estimating Implied Volatility in Option Pricing' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
