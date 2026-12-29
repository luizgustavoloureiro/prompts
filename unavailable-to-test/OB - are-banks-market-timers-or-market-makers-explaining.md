# OB - are-banks-market-timers-or-market-makers-explaining (1994)

Paper: https://doi.org/10.17016/ifdp.1994.484

Paper claim (abstract/summary, unproven until replicated): We analyze the foreign exchange trading earnings of large U.S commercial banks over the past several years. In particular, we use several approaches to try to determine to what extent these profits can be attributed either to position-taking by banks or to the provision of intermediation services to bank customers. The results can be summarized as follows. First, banks appear to generate a substantial portion of their foreign exchange earnings from making markets in conventional spot and forward foreign exchange contracts. In addition, some indirect evidence supports anecdotal reports that intermediation in volatility-related products (e.g., options contracts) has been a significantly profitable activity. Finally, on average, positions in currencies do not appear to contribute to profits. Tests applied to monthly and daily data on banks' portfolio positions suggest that banks cannot accu

Prompt: Build and evaluate 'Are Banks Market Timers or Market Makers? Explaining Foreign Exchange Trading Profits' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
