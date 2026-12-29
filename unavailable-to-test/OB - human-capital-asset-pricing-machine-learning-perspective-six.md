# OB - human-capital-asset-pricing-machine-learning-perspective-six (2025)

Paper: https://doi.org/10.61351/mf.v3i4.416

Paper claim (abstract/summary, unproven until replicated): The study aims to extend the Fama-French five-factor model by adding human capital as the sixth factor, with a specific focus on Pakistan's frontier market. Additionally, we also test the efficacy of three estimation approaches, OLS, ARIMAX, and LSTM-RNN, by comparing their predictive power. Employing a machine learning approach to assess the predictive power of estimation techniques offers fresh insights into the importance of contextual and market-specific factors. The study provides empirical evidence that the complexity of deep learning models is not always an advantage, especially in ‘underdeveloped’ markets that lack high-frequency market data and large datasets. Additionally, our results also support the inclusion of the sixth factor (human capital) in the asset pricing model. The findings show that firms with high investment in human capital exhibit a positive premium, whereas fi

Prompt: Build and evaluate 'Human capital in asset pricing: A machine learning perspective on the six-factor model for Pakistan's equity market' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
