# OB - market-integraton-liquidity-dynamics-evidence-multinational-stablecoin (2025)

Paper: https://doi.org/10.17261/pressacademia.2025.2024

Paper claim (abstract/summary, unproven until replicated): Purpose- This study investigates how multinational stablecoin adoption reshapes market liquidity and cross-border financial integration across advanced and emerging economies, with particular attention to financially constrained and high-volatility jurisdictions. It examines whether stablecoins constitute a structural layer of global liquidity provision and market linkage or primarily reinforce speculative and cyclical dynamics in digital asset markets, and identifies regulatory and macro-financial conditions under which stablecoin-driven integration enhances resilience versus amplifying vulnerabilities. Methodology- The analysis uses a balanced monthly panel of 156 countries from January 2024 to July 2025, combining high-frequency on-chain transaction data for major stablecoins with market microstructure indicators and macroeconomic controls. Country- and time-fixed effects regressions 

Prompt: Build and evaluate 'Market integratıon and liquidity dynamics: evidence from multinational stablecoin adoption' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
