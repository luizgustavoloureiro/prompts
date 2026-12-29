# OB - modelization-calibration-power-law-distribution-stock-market-maximizat (2023)

Paper: https://doi.org/10.1155/2023/8880544

Paper claim (abstract/summary, unproven until replicated): Proper description of the return distribution is crucial for investment practitioners. The underestimation of the tail risk may lead to severe consequences, even for assets with moderate fluctuations. However, many empirical studies found that the distribution tails of many financial assets drop off more slowly than the Gaussian distributions. Therefore, we intend to model and calibrate the heavy tails observed in financial fluctuations in this study. By maximizing the Varma entropy with value-at-risk and expected shortfall constraints, we obtain the probability distribution of stock return and observe that the tail of stock return distribution is a power law. Since the variance of the real stock portfolio may be a random variable, using the mean-VaR-ES constraints to maximize the Varma entropy effectively avoids the problem of assuming that the variance is a constant value under the tra

Prompt: Build and evaluate 'Modelization and Calibration of the Power-Law Distribution in Stock Market by Maximization of Varma Entropy' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
