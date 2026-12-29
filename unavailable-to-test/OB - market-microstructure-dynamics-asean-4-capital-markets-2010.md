# OB - market-microstructure-dynamics-asean-4-capital-markets-2010 (2026)

Paper: https://doi.org/10.35609/gcbssproceeding.2026.1(92)

Paper claim (abstract/summary, unproven until replicated): This study develops an integrated and longitudinal investigation of market microstructure dynamics across four principal ASEAN equity markets—Indonesia, Singapore, Thailand, and Malaysia—over the 2010–2025 period. The analysis concentrates on the structural interaction between liquidity provision, price discovery efficiency, and regulatory architecture within the context of three major global disturbances: the 2013 Taper Tantrum, the COVID-19 systemic shock (2020–2021), and the global monetary tightening cycle (2022–2025). While existing literature largely examines microstructure components in isolation or within single-country settings, this research reconceptualizes regulation as an endogenous moderating mechanism that shapes the dynamic interplay between liquidity and informational efficiency. The central proposition is that institutional robustness determines shock absorption capacit

Prompt: Build and evaluate 'Market Microstructure Dynamics in ASEAN-4 Capital Markets (2010 -2025): Liquidity Architecture, Price Discovery Mechanisms, and Regulatory Moderation under Systemic Shocks' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
