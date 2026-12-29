# PD - option-pricing-stochastic-volatility-information-time-vs-calendar (1996)

Paper: https://doi.org/10.1287/mnsc.42.7.974

Paper claim (abstract/summary, unproven until replicated): Empirical evidence has shown that subordinated processes represent well the price changes of stocks and futures. Using either transaction counts or trading volume as a proxy for information arrival, it supports the contention that volatility is stochastic in calendar-time because of random information arrival, and thus becomes stationary in information-time. This contention has also been supported later in theoretical models. In this paper we investigate the implication of this contention to option pricing. First we price the option in calendar-time where the return of the underlying asset follows a jump subordinated process. We extend Rubinstein's (Rubinstein, M. 1976. The valuation of uncertain income streams and the valuation of options. Bell J. Econom. Management Sci. 7 407–425.) and Ross's (Ross, S. 1989a. Information and volatility: The no-arbitrage martingale approach to timing an

Prompt: Build and evaluate 'Option Pricing with Stochastic Volatility: Information-Time vs. Calendar-Time' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
