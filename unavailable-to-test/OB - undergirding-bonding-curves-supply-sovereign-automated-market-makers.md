# OB - undergirding-bonding-curves-supply-sovereign-automated-market-makers (2025)

Paper: https://doi.org/10.1145/3716177

Paper claim (abstract/summary, unproven until replicated): Conventional exchanges and market makers facilitating initial public offerings and market making of tokens are prone to illicit practices. Automated Market Makers (AMMs) and, especially, Supply-sovereign AMMs (sAMMs) seem to tackle those challenges by employing persistent and transparent market making strategies. AMM designs typically serve two purposes: (1) facilitating the exchange of tokens not issued by the AMM and (2) enabling the issuance and exchange of tokens by the AMM itself, known as supply-sovereign AMM (sAMMs). In this work, we establish the foundations of bonding curve representations for these two AMM designs and explore their relationships. We introduce Undergirding Bonding Curve (UBC)-based sAMMs, a novel design of sAMMs well suited to represent continuous value growth and to support all project phases, from raising capital to mature and late phases. This is achieved by 

Prompt: Build and evaluate 'Undergirding Bonding Curves: Supply-sovereign Automated Market Makers Enabling Liquidity and Sustainable Financing' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
