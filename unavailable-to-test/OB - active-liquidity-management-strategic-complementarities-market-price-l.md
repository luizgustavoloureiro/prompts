# OB - active-liquidity-management-strategic-complementarities-market-price-l (2026)

Paper: https://doi.org/10.1287/mnsc.2022.02095

Paper claim (abstract/summary, unproven until replicated): This paper examines how market uncertainty impacts the liquidity premium through a demand-side channel. I find that equity mutual funds actively increase the liquidity of their portfolios in response to increased redemptions during market stress. Liquidity preservation is more intense for funds more exposed to strategic complementarities. I show that a stock’s relative illiquidity within a fund’s portfolio is a key determinant in flow-induced rebalancing decisions, whereby funds follow a liquidation “pecking order.” This “flight-to-liquidity” is associated with increases in the liquidity premium and affects individual stocks’ reversal performance: Stocks held by more fragile funds and those with higher illiquidity ranks within funds’ portfolios experience greater returns to liquidity provision during market stress. This paper was accepted by Victoria Ivashina, finance. Supplemental Mater

Prompt: Build and evaluate 'Active Liquidity Management, Strategic Complementarities, and Market Price of Liquidity' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
