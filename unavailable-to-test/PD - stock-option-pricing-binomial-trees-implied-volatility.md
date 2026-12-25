# PD - stock-option-pricing-binomial-trees-implied-volatility (2024)

Paper: https://doi.org/10.20956/j.v20i3.34476

Paper claim (abstract/summary, unproven until replicated): The Black-Scholes model provides an analytical solution in option pricing and has been widely used in finance. This model assumes constant volatility. Pricing option incorporating implied volatility is conducted using implied binomial tree. This study aims to simulate the prices of put options and call options using implied binomial trees, binomial trees and the Black-Scholes model and determine the factors that influence option prices. The simulation was conducted using Matlab. The option price resulted from implied binomial tree and binomial tree are compared with the option prices of the Black-Scholes model to determine the difference of option prices with constant volatility and option prices incorporating implied volatility. The implied binomial tree method provides better option prices than the binomial tree based on small relative error value to the Black-Scholes model. This is ca

Prompt: Build and evaluate 'Stock Option Pricing Using Binomial Trees with Implied Volatility' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
