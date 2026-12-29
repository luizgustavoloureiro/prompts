# OB - implementing-high-frequency-trading-regulation-critical-analysis-curre (2017)

Paper: https://doi.org/10.36639/mbelr.6.2.implementing

Paper claim (abstract/summary, unproven until replicated): Technological developments in securities markets, most notably high frequency trading, have fundamentally changed the structure and nature of trading over the past fifty years. Policymakers, both domestically and abroad, now face many new challenges influencing the secondary market’s effectiveness as a generator of economic growth and stability. Faced with these rapid structural changes, many are quick to denounce high frequency trading as opportunistic and parasitic. This article, however, instead argues that while high frequency trading presents certain general risks to secondary market efficiency, liquidity, stability, and integrity, the practice encompasses a wide variety of strategies, many of which can enhance, not inhibit, the secondary trading market’s core goals. This article proposes a regulatory model aimed at maximizing high frequency trading’s beneficial effects on secondary

Prompt: Build and evaluate 'Implementing High Frequency Trading Regulation: A Critical Analysis of Current Reforms' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
