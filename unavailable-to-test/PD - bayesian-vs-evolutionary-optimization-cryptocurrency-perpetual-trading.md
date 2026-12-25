# PD - bayesian-vs-evolutionary-optimization-cryptocurrency-perpetual-trading (2026)

Paper: https://doi.org/10.3390/math14050761

Paper claim (abstract/summary, unproven until replicated): Hyperparameter optimization for cryptocurrency trading strategies encounters distinct challenges owing to continuous operation, volatility rates 3–4 times higher than equity indices, and price dynamics influenced by market sentiment. Bayesian optimization (Tree-Structured Parzen Estimator, TPE) and evolutionary algorithms (Differential Evolution, DE) are great for machine learning, but there are not many systematic comparisons for trading cryptocurrencies. This research evaluates Random Sampling, TPE, and DE through 36 factorial experiments, comprising 3 trading strategies (3, 4, and 5 hyperparameters) × 3 optimizers × 4 cryptocurrency pairs (BTC/USDT, ETH/USDT, INJ/USDT, SOL/USDT), resulting in 14,400 backtesting trials with walk-forward validation. TPE won 75% of strategy–asset pairs (9 of 12), reaching 90% of optimal performance within 13–17% of trial budgets. We find strategy-specifi

Prompt: Build and evaluate 'Bayesian vs. Evolutionary Optimization for Cryptocurrency Perpetual Trading: The Role of Parameter Space Topology' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
