# PD - thematic-analysis-fatwas-bitcoin-cryptocurrency (2025)

Paper: https://doi.org/10.58932/muld0061

Paper claim (abstract/summary, unproven until replicated): The global expansion of Bitcoin and cryptocurrencies brings unanswered questions of the Islamic finance that are legal in nature. The existing research is divided into two camps, namely, total prohibition, or conditional acceptance. It is a thematic analysis of 32 public fatwas (2014-2024) of 12 Islamic jurisdictions in the first systematic analysis. The application of cryptocurrencies and their Shariah acceptability are analyzed. This paper applies the six-stage model offered by Braun and Clarke and it establishes five key jurist themes. The former theme is the ambiguity of the issue of whether cryptocurrencies are to be treated as mal (property) or thamaniyyah (money). The second theme talks about gharar, i.e., excessive uncertainty that is caused by volatility, lack of transparency and regulatory instability. The third theme concerns speculation by trading which is similar to maysir (

Prompt: Build and evaluate 'A Thematic Analysis of Fatwas on Bitcoin and Cryptocurrency' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
