# PD - american-option-pricing-particle-filtering-under-stochastic-volatility (2014)

Paper: https://doi.org/10.1515/jssi-2014-0505

Paper claim (abstract/summary, unproven until replicated): A particle filter based method to price American option under partial observation framework is introduced. Assuming the underlying price process is driven by unobservable latent factors, the pricing methodology should contain inference on latent factors in addition to the original least-squares Monte Carlo approach of Longstaff and Schwartz. Sequential Monte Carlo is a widely applied technique to provide such inference. Applications on stochastic volatility models has been introduced by Rambharat, who assume that volatility is a latent stochastic process, and capture information about it using particle filter based “summary vectors”. This paper investigates this particle filter based pricing methodology, with an extension to a stochastic volatility jump model, stochastic volatility correlated jump model (SVCJ), and auxiliary particle filter (APF) introduced first by Pitt and Shephard. In

Prompt: Build and evaluate 'American Option Pricing Using Particle Filtering Under Stochastic Volatility Correlated Jump Model' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
