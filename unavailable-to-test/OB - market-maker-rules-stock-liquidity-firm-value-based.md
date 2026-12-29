# OB - market-maker-rules-stock-liquidity-firm-value-based (2025)

Paper: https://doi.org/10.1108/ara-06-2024-0172

Paper claim (abstract/summary, unproven until replicated): Purpose The purpose of this paper is to investigate the relationship between market maker rules and firm value in the National Equities Exchange and Quotations (NEEQ) market and explore the effectiveness channel mechanism for the influence of the market maker system on firm value. Design/methodology/approach The methodology used in this paper is difference-in-differences (DIDs) model for empirical analysis. The data of firms listed on the New Third Board from 2006 to 2020 were used as a sample, and the final sample comprised 13,374 firm-year observations. Findings The results show that implementing market maker rules significantly enhances firm market value. Analysis further reveals that this positive effect is primarily mediated through improved stock liquidity, technology research and development expenses and government subsidies. What's more, this paper extends the examination to hete

Prompt: Build and evaluate 'Market maker rules, stock liquidity and firm value – based on empirical evidence of listed firms from the NEEQ market in China' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
