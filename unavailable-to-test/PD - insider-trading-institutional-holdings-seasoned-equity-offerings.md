# PD - insider-trading-institutional-holdings-seasoned-equity-offerings (2018)

Paper: https://doi.org/10.3390/jrfm11030053

Paper claim (abstract/summary, unproven until replicated): We investigate three issues about the impact of insider trades and institutional holdings on seasoned equity offerings (SEOs). First, we test how insider trades affect the trading behavior of institutional investors in SEOs. Second, we test whose trading behavior, either insiders or institutional investors, has greater explanatory power for the performance of SEO firms after issuing new stocks. Third, we analyze the industry-wide spillover effects of insider trades and institutional holdings. Empirically, we find that insiders and institutional investors of SEO firms may utilize similar information in their transactions because insider trades induce similar trading behavior for institutional investors. In addition, insider trades, relative to institutional holdings, have greater explanatory power for SEO firm’s long-term performance. Finally, compared with insider trades, institutional h

Prompt: Build and evaluate 'Insider Trading and Institutional Holdings in Seasoned Equity Offerings' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
