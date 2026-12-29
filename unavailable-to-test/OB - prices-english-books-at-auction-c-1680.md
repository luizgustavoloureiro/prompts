# OB - prices-english-books-at-auction-c-1680 (2019)

Paper: https://doi.org/10.1093/library/20.4.501

Paper claim (abstract/summary, unproven until replicated): Abstract Scholars have noted the significance and spread of the second-hand book trade in seventeenth-century England, but so far little information about the books and their prices has been available. This essay examines the evidence from annotations to an early book auction catalogue relating to ten auctions that took place in London between 1676 and 1682, providing the prices for thousands of books. A comparison between the prices for which books sold at auction, and the prices of the same books new in the Term Catalogues in the decade prior to these auctions reveals that most of the relatively new books sold at auction for a considerable discount off their retail price. For older books, the prices primarily depended on condition and demand rather than the expense of producing the book or its age. This shows a turn towards a customer-driven pricing structure which has significant impl

Prompt: Build and evaluate 'Prices of English Books at Auction c . 1680' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
