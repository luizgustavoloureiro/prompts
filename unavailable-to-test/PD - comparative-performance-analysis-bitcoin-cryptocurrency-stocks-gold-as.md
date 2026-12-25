# PD - comparative-performance-analysis-bitcoin-cryptocurrency-stocks-gold-as (2023)

Paper: https://doi.org/10.36067/jbis.v5i2.214

Paper claim (abstract/summary, unproven until replicated): Based on data from the Indonesian Central Securities Depository (KSEI), more people are investing in the capital market due to easy access and education through technology. This study compares the performance of Bitcoin, stocks, and gold to help investors make informed choices. The sample consists of monthly closing prices for these three investments from January 1, 2018, to April 30, 2023, with a total of 192 data. Results show no significant return difference between Bitcoin, LQ45 stock, and UBS gold. However, there are significant differences in risk between these three investments. Performance calculations using Sharpe, Treynor, and Jensen methods also show significant differences. Based on the research, LQ45 stock is the best investment option for investors.

Prompt: Build and evaluate 'Comparative performance analysis of bitcoin cryptocurrency, stocks and gold as investments alternative' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
