# OB - corporate-bond-trading-limit-order-book-exchange (2017)

Paper: https://doi.org/10.1093/rof/rfx054

Paper claim (abstract/summary, unproven until replicated): We investigate the trading of corporate bonds (c-bonds) by an open limit order book (LOB) mechanism. To do so, we use the case of the Tel Aviv Stock Exchange (TASE) as a laboratory, in which both stocks and c-bonds are traded by an LOB mechanism. Contrary to the OTC market in the USA, the TASE c-bond market is liquid with narrow spreads and low price dispersion. The short-term traders (STT), who are the analog of the market makers in the LOB, have small trading rents and unconcentrated activity (a low Herfindahl index). In the cross-section of bonds, the low concentration is related to low spreads, low price dispersion, and small STT rents. The non-STT [including retail investors (RIs), whose participation is significant] competes with the STT on quotation and tends to tighter quotes. RIs’ activity contributes to narrower spreads.

Prompt: Build and evaluate 'Corporate Bond Trading on a Limit Order Book Exchange' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
