# OB - does-pre-opening-session-impact-market-volatility-liquidity (2010)

Paper: https://doi.org/10.24123/jmb.v9i2.162

Paper claim (abstract/summary, unproven until replicated): On February 4, 2004, the Indonesian Stock Exchange (IDX) was implemented the changed its trading rules from continuous open to opening call, called pre-opening session. The purpose of this trading rules changed is to improve market liquidity. Previous study found that the opening call would reduce the volatility and spread at the opening call than the continuous open. These studies analyze market volatility and liquidity (trade base and order base) using intra-day data from the Indonesian Stock Exchange, where this market uses pre-opening session as the opening call. More than 100,000 transactions were used in this study with one- month period. The results of this study are contradicts to the previous studies. Using the opening call does not reduced market volatility, especially at the opening trade. The opening trade is more volatile then closing trade. Using the opening call do not imp

Prompt: Build and evaluate 'DOES PRE-OPENING SESSION IMPACT MARKET VOLATILITY AND LIQUIDITY?' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
