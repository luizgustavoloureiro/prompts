# OB - market-making-liquidity-provision-role-market-makers-financial (2025)

Paper: https://doi.org/10.30574/wjaets.2025.15.2.0535

Paper claim (abstract/summary, unproven until replicated): Market making serves as a cornerstone function in financial markets by ensuring continuous liquidity through the provision of bid and ask quotes across various asset classes. This scholarly examination traces the evolution of market making from its historical origins to its contemporary algorithmic manifestations, exploring the fundamental principles that govern spread mechanics, inventory management, and regulatory considerations. The analysis evaluates market makers' critical functions in liquidity provision, price discovery, volatility reduction, and transaction cost efficiency. Risk management strategies—encompassing hedging techniques, adverse selection mitigation, operational safeguards, and stress testing protocols—are examined in detail. Technological developments, particularly the rise of high-frequency trading, artificial intelligence applications, and decentralized finance mod

Prompt: Build and evaluate 'Market making and liquidity provision: The role of market makers in financial markets' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
