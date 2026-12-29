# PD - empirical-analysis-impact-stock-index-futures-trading-securities (2002)

Paper: https://doi.org/10.1016/s1058-3300(01)00036-2

Paper claim (abstract/summary, unproven until replicated): Stock index futures contracts (SIFCs) were developed in part to allow equity investors to conveniently hedge portfolio risks. Therefore, we may expect to observe smaller bid/ask spreads among NASDAQ equities following the introduction of trading in SIFCs. The potential transactions cost reduction results from the enhanced ability of dealers to hedge their inventory risk. Accordingly, we analyze the daily returns and bid/ask spreads of all CRSP‐listed NASDAQ stocks for a 10‐year period surrounding the introduction of three SIFCs in order to determine whether the introduction of these contracts has affected transactions costs in the NASDAQ equity market. Our results indicate that bid/ask spreads narrowed significantly following the introduction of stock index futures trading. Moreover, the behavior of the spreads leads us to the conclusion that risk reduction through cost‐effective hedging

Prompt: Build and evaluate 'An empirical analysis of the impact of stock index futures trading on securities dealers' inventory risk in the NASDAQ market' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
