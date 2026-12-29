# OB - forecasting-chinas-government-bond-yield-curve-dynamic-nelsonsiegel (2026)

Paper: https://doi.org/10.36347/sjpms.2026.v13i11.003

Paper claim (abstract/summary, unproven until replicated): The government bond yield curve serves is a key benchmark for monitoring macroeconomic conditions, evaluating the transmission of monetary policy, and pricing fixed-income securities. This study uses daily yield data for 13 representative maturities of Chinese government bonds over the period from 2015 to 2024. The dynamic Nelson–Siegel (DNS) model, combined with the Kalman filter, is employed to estimate three latent factors level, slope, and curvature and to conduct out-of-sample forecasting using trading-day data from 2025. The results show that the DNS model effectively captures medium- and long-term movements in the government bond yield curve, but performs less well in reflecting high-frequency shocks at the short end. The results also indicate that the AR(1) model effectively captures the overall dynamic patterns of the yield curve. These findings have practical implications for b

Prompt: Build and evaluate 'Forecasting China’s Government Bond Yield Curve Using the Dynamic Nelson–Siegel Model' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
