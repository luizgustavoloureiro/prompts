# OB - artificial-intelligence-enhancing-high-frequency-trading-strategies (2025)

Paper: https://doi.org/10.25163/business.3110311

Paper claim (abstract/summary, unproven until replicated): In the world of trading and complex market transactions, technology has greatly revolutionized and adapted to the fast-growing data and complexities of modern trading strategies. Computers and advanced algorithms have paved the way for a more digitalized world where virtual transactions are common place. Not only can people buy and sell products online, but can also do these transactions automatically. However, thanks to complex AI and ML algorithms; high-frequency trading or HFT strategies can be formulated for highly efficient and optimized automated trading. There are various HFT firms that uses complex ML and AI algorithms to identify and dynamically adjust buying or selling prices according to available market data to maximize profit and save time. Various businesses can take advantage of HFT strategies to optimize selling and buying frequencies. Relevant data is required for execut

Prompt: Build and evaluate 'Artificial Intelligence in Enhancing High Frequency Trading Strategies' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
