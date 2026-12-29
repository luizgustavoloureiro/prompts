# PD - comparative-analysis-deep-learning-models-cryptocurrency-price-predict (2025)

Paper: https://doi.org/10.15388/batp.2025.10

Paper claim (abstract/summary, unproven until replicated): This research examines deep-learning and machine-learning models for cryptocurrency price prediction, with a keen focus on Bitcoin (BTC), Ethereum (ETH), Ripple (XRP), and Solana (SOL). Cryptocurrencies exhibit high volatility, non-linear behavior and are able to react strongly to exogenous events, making their prediction and forecasting challenging. The primary aim of this research is to determine which predictive models yield optimal performance in characterizing these complexities and to provide empirical guidance on real-life investment and risk-management applications. Four approaches were used for this forecasting: Long Short-Term Memory (LSTM), Gated Recurrent Unit (GRU), a combination of LSTM-GRU models, and Stochastic Gradient Descent (SGD) regression. The daily historical data were used to train and test each model on different forecast horizons, and performance was measured ac

Prompt: Build and evaluate 'Comparative Analysis of Deep Learning Models for Cryptocurrency Price Predictions: Evidence Based on Bitcoin (BTC), Ethereum (ETH), Ripple (XRP) and Solana (SOL)' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
