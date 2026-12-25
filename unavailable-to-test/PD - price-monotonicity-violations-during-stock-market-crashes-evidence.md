# PD - price-monotonicity-violations-during-stock-market-crashes-evidence (2023)

Paper: https://doi.org/10.1002/fut.22480

Paper claim (abstract/summary, unproven until replicated): This study empirically tests whether price violations, as defined by Bakshi, Cao, and Chen (2000), show different patterns in response to market shocks. Specifically, we analyze the Chinese options market during a period covering a stock market crash and a series of trading restrictions in the Chinese derivatives markets. Our results confirm the significant changes of the defined violations in the face of unexpected shocks, and more importantly, we interpret such variations from the perspective of information spillovers. Our findings suggest that the stock market crash prompts informed traders in the Chinese options market to frequently adjust their positions on put options, exacerbating the misunderstandings and overreactions to new information. Further, the regulatory shock in the derivatives markets diminishes the efficiency of information incorporation for both options and spot marke

Prompt: Build and evaluate 'Price monotonicity violations during stock market crashes: Evidence from the SSE 50 ETF options market' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
