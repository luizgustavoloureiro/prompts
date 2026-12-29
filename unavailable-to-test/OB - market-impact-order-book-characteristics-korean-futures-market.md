# OB - market-impact-order-book-characteristics-korean-futures-market (2011)

Paper: https://doi.org/10.1142/s0129183111016889

Paper claim (abstract/summary, unproven until replicated): We have examined the order book characteristics and market impact on the Korean stock index futures market (KOSPI 200 index futures). The distribution of order volumes generally follows power-law distribution. The estimated exponents are 1.9 for market order, 2.5 for limit order, and 2.1 for cancel order. This result is different from the case of stocks where the exponent of market order is larger than that of limit order. The order likelihood is distinctively high in every 50's of order volume, which implies the behavioral characteristics of human preference on round-up numbers. The distributions of bid–ask spread and the best quotes volume provide the evidence of the liquidity of KOSPI 200 index futures market. We have obtained the concave relationship between market impact and transaction volume as well. Finally, the market response behavior is observed regarding various transaction s

Prompt: Build and evaluate 'MARKET IMPACT AND ORDER BOOK CHARACTERISTICS IN THE KOREAN FUTURES MARKET' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
