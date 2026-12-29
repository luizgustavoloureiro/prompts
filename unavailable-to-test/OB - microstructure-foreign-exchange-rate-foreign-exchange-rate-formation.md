# OB - microstructure-foreign-exchange-rate-foreign-exchange-rate-formation (2005)

Paper: https://doi.org/10.2298/eka0564063v

Paper claim (abstract/summary, unproven until replicated): The subject matter of market microstructure analysis are processes through which investor activities are transferred to quantities and prices. This direction indicates the fact that has been unjustifiably neglected in fundamental theories ? foreign exchange rate results from the interactions between market participants. Spot foreign exchange market can best be described as a decentralised market with a number of dealers. There is no organised physical place (stock exchange) where dealers meet their clients nor is there an electronic system which enables quotations of all dealers in a currency market to be simultaneously shown on the screen. The theory of order flows has resulted from the answer to the essential question of market microstructure: do trading mechanisms affect the price formation process of the trading subject, and how do they affect it. Information is scattered and not ava

Prompt: Build and evaluate 'The microstructure of foreign exchange rate and foreign exchange rate formation' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
