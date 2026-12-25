# OB - music-sentiment-stock-market-vietnam (2023)

Paper: https://doi.org/10.1108/jabes-07-2022-0170

Paper claim (abstract/summary, unproven until replicated): Purpose By extending Edmans et al .’s (2021) music sentiment measures to the Vietnam market, the authors aim to investigate the impacts of music sentiment on stock market returns and volatility. Design/methodology/approach The authors adopted Edmans et al .’s (2021) music-based sentiment to proxy for investor mood. The current study uses linear regression analysis. Findings The authors find that music sentiment is significantly and positively related to both stock returns and stock market volatility. The authors also show that music sentiment has a contagious effect: Global music sentiment and those in the United States, France and Hong Kong are significant drivers of the Vietnamese stock market. The authors also examine the effect on different industry returns and find that returns on stocks of firms in the communication services, consumer discretionary, consumer staples, energy, financ

Prompt: Build and evaluate 'Music sentiment and the stock market in Vietnam' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
