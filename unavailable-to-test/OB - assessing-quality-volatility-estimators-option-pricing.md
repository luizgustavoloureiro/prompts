# OB - assessing-quality-volatility-estimators-option-pricing (2013)

Paper: https://doi.org/10.1515/snde-2012-0075

Paper claim (abstract/summary, unproven until replicated): The aim of this paper is to measure and assess the accuracy of different volatility estimators based on high frequency data in an option pricing context. For this, we use a discrete-time stochastic volatility model based on Auto-Regressive-Gamma (ARG) dynamics for the volatility. First, ARG processes are presented both under historical and risk-neutral measure, in an affine stochastic discount factor framework. The model parameters are estimated exploiting the informative content of historical high frequency data. Secondly, option pricing is performed via Monte Carlo techniques. This framework allows us to measure the quality of different volatility estimators in terms of mispricing with respect to real option data, leaving to the ARG volatility model the role of a tool. Our analysis points out that using high frequency intra-day returns allows to obtain more accurate ex post estimation 

Prompt: Build and evaluate 'Assessing the quality of volatility estimators via option pricing' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
