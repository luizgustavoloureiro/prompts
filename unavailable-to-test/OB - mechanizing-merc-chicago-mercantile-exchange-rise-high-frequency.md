# OB - mechanizing-merc-chicago-mercantile-exchange-rise-high-frequency (2015)

Paper: https://doi.org/10.1353/tech.2015.0102

Paper claim (abstract/summary, unproven until replicated): This article investigates one important strand in the evolution of today’s high-frequency trading or HFT (the fast, automated trading of large numbers of financial securities). That strand is the history of the automation of trading on what has become the world’s most prominent futures exchange, the Chicago Mercantile Exchange or Merc. The process of the automation of the Merc was episodic, often driven by responses to perceived external threats, and involved both “local” politics and transnational considerations. The article discusses the relationship between the Merc’s automation and the embodied, deeply social trading practices of the Merc’s open-outcry trading pits, and compares how the Merc was mechanized with the quite different—and in a sense more explicitly “social”—project of automation launched by the Merc’s rival, the Chicago Board of Trade.

Prompt: Build and evaluate 'Mechanizing the Merc: The Chicago Mercantile Exchange and the Rise of High-Frequency Trading' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
