# PD - information-content-insider-filings-after-stock-repurchase-seasoned (2020)

Paper: https://doi.org/10.1002/ijfe.1928

Paper claim (abstract/summary, unproven until replicated): This paper examines the information content of insider filings after stock repurchase and seasoned equity issue (SEOs) announcements. We find that when firms and insiders trade in the same directions, the absolute value of the market reaction to insiders' purchase filings after stock repurchase announcements is larger than that to insiders' sale filings after SEO announcements. Thus, although insiders' sale filings after SEO announcements still suggest that the stocks are overvalued, the signals may be less informative owing to the confounding effect of some insiders' liquidity needs. When the firms and insiders trade in opposite directions, insiders' purchases after a firm's sale dominate insiders' sales after a firm's purchase, since insiders' purchase always convey positive information about a firm's future. When the firms and insiders trade in the same direction, the abnormal returns

Prompt: Build and evaluate 'Information content of insider filings after stock repurchase and seasoned equity issue announcements' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
