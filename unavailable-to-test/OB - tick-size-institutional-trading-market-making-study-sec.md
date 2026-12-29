# OB - tick-size-institutional-trading-market-making-study-sec (2022)

Paper: https://doi.org/10.1142/s2010139222500082

Paper claim (abstract/summary, unproven until replicated): Using the 2016 SEC Tick Size Pilot Program, we study the effects of an increase in tick size on institutional trading, market making costs, profitability, and activities. We find that increasing the tick size deters institutional trading participation, as it results in unfavorable stock characteristics, such as greater price impact and depressed share prices. In particular, we show that the implementation of the pilot program creates a substitution effect, which causes mutual funds to migrate from pilot (wider-tick) stocks to control (narrower-tick) peers. Furthermore, we document that widening the tick size increases adverse selection and inventory costs and thus reduces market making profitability, leading to lower market-making activities. Further analysis shows that these adverse effects can be attributed to the trade-at rule that prevents price-matching in non-displaying trading cen

Prompt: Build and evaluate 'Tick Size, Institutional Trading, and Market Making: A Study of the SEC Tick Size Pilot Program' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
