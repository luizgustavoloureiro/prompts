# OB - public-issues-stock-exchange-trading-investor-protection-nepal (2000)

Paper: https://doi.org/10.83842/swx4eb61

Paper claim (abstract/summary, unproven until replicated): Securities markets in Nepal emerged from a narrow base of government stock, bank shares, and quoted companies inherited from older joint stock practice, and acquired institutional form through the Securities Exchange Act of 1983, the opening of Nepal Stock Exchange Limited in 1993, and establishment of the Securities Board of Nepal in 1993. Public limited companies sought capital through prospectus issues approved and registered under company and securities legislation, while debentures, treasury instruments, and development bonds supplied a government securities segment supervised by Nepal Rastra Bank (Nepal Stock Exchange Limited 1999). Market capitalisation remained small in relation to bank deposits, share transfer depended upon deeds and registers maintained in Kathmandu, and most households held securities indirectly through banks or not at all. The legal problem joined disclosure 

Prompt: Build and evaluate 'Public Issues, Stock Exchange Trading, and Investor Protection in Nepal' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
