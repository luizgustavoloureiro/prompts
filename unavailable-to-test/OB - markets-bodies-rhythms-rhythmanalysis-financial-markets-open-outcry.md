# OB - markets-bodies-rhythms-rhythmanalysis-financial-markets-open-outcry (2015)

Paper: https://doi.org/10.1177/0263775815600444

Paper claim (abstract/summary, unproven until replicated): This article explores the relationship between bodily rhythms and market rhythms in two distinctly different financial market configurations, namely the open-outcry pit (prevalent especially in the early 20th century) and present-day high-frequency trading. Drawing on Henri Lefebvre's rhythmanalysis, we show how traders seek to calibrate their bodily rhythms to those of the market. We argue that, in the case of early-20th-century open-outcry trading pits, traders tried to enact a total merger of bodily and market rhythms. We also demonstrate how, in the 1920s and '30s, market observers began to respond to a widely perceived problem, namely that market rhythms might be contagious and that some form of separation of bodily and market rhythms might therefore be needed. Finally, we show how current high-frequency trading, despite being purely algorithmic, does not render the traders' bodies 

Prompt: Build and evaluate 'Markets, bodies, and rhythms: A rhythmanalysis of financial markets from open-outcry trading to high-frequency trading' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
