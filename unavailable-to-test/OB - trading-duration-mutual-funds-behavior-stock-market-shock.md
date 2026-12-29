# OB - trading-duration-mutual-funds-behavior-stock-market-shock (2011)

Paper: https://doi.org/10.1108/20441391111144095

Paper claim (abstract/summary, unproven until replicated): Purpose The purpose of this paper is to explain what information is contained in mutual funds' trading behaviors and to try to further assess the impact on the stock market. Design/methodology/approach The objective is achieved by an empirical examination using the high‐frequency intraday data. The main methods used for the research are the autoregressive conditional duration model and the UHF‐GARCH model. Findings This paper gives an empirical study of mutual funds' behavior on two aspects. The first aspect is the direct impact on micro variables. The results show that mutual funds changing their positions will have different influences to the spread, adding position broadens the spread, while decreasing position makes the spread narrow; behaviors of funds change the clustering characteristic of the duration. The second aspect is the impact on the relationships among micro variables. Th

Prompt: Build and evaluate 'Trading duration, mutual funds behavior and stock market shock' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
