# OB - high-frequency-enhanced-var-robust-univariate-realized-volatility (2024)

Paper: https://doi.org/10.1371/journal.pone.0303962

Paper claim (abstract/summary, unproven until replicated): In the field of financial risk management, the accuracy of portfolio Value-at-Risk (VaR) forecasts is of critical importance to both practitioners and academics. This study pioneers a comprehensive evaluation of a univariate model that leverages high-frequency intraday data to improve portfolio VaR forecasts, providing a novel contrast to both univariate and multivariate models based on daily data. Existing research has used such high-frequency-based univariate models for index portfolios, it has not adequately studied their robustness for portfolios with diverse risk profiles, particularly under changing market conditions, such as during crises. Our research fills this gap by proposing a refined univariate long-memory realized volatility model that incorporates realized variance and covariance metrics, eliminating the necessity for a parametric covariance matrix. This model captures the

Prompt: Build and evaluate 'High-frequency enhanced VaR: A robust univariate realized volatility model for diverse portfolios and market conditions' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
