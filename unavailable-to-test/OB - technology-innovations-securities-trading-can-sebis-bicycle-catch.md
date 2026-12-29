# OB - technology-innovations-securities-trading-can-sebis-bicycle-catch (2016)

Paper: https://doi.org/10.55496/ntnk4469

Paper claim (abstract/summary, unproven until replicated): Algorithmic high-frequency trading is a techinnovation of securities trading. It is enabled by high-tech trading algorithms and communication and computing infrastructure that allows traders to profit based on the speed and volume of their trading, rather than by trading based on conventional trading fundamentals. However, its strategies have become ubiquitous with market manipulation, regulatory arbitrage and clouding the ability of investors to accurately read the market. Understandably, regulators have been making efforts to protect the markets and stay abreast with the rapid evolution of highfrequency trading. In this endeavour, the U.K. Financial Services Authority remarked that regulators are riding bicycles to chase down the high-frequency trading Ferrari. Further, this Ferrari seems to constantly change its license-plate, routes and appearance. This has complicated efforts to pre

Prompt: Build and evaluate '"Technology Innovations in Securities Trading: Can SEBI’s Bicycle Catch the High- Frequency Trading Ferrari"' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
