# OB - informationhedging-disclosures-insider-trading (2016)

Paper: https://doi.org/10.1111/jbfa.12224

Paper claim (abstract/summary, unproven until replicated): I model the effect of disclosure on the tradeoff between information risk, liquidity risk, and price risk for a well‐informed, risk‐averse insider. Revealing some information before trading decreases the variability of the insider's information advantage and thus reduces his information risk. Disclosure also lowers adverse selection costs for market makers, which reduces the insider's liquidity risk by increasing his trading flexibility. However, disclosure increases price risk for the insider because the price fully reflects the revealed information. The reduction in information and liquidity risks outweigh the rise in price risk when the insider is less risk averse because a less risk‐averse insider's information‐based motive for trading is stronger than his hedging motive. The opposite relation holds when the insider is more risk averse. Therefore, a less (more) risk‐averse insider ex

Prompt: Build and evaluate 'Information‐Hedging Disclosures and Insider Trading' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
