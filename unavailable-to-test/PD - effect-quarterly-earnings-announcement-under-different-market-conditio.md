# PD - effect-quarterly-earnings-announcement-under-different-market-conditio (2014)

Paper: https://doi.org/10.1108/jibr-09-2013-0087

Paper claim (abstract/summary, unproven until replicated): Purpose – The main purpose of this research study is to investigate the impact of quarterly earnings announcements on stock price movement of the firms constituting the SENSEX under two different market conditions – booming followed by recessionary. Analysis of price effect of quarterly earnings announcements during the five-year period prior to trading suspension, which is also characterized by a booming market condition have been made. Similar analysis during the five-year period following the trading suspension and marked by recessionary market condition has also been carried out side by side. Design/methodology/approach – Event study methodology using daily returns and market model has been used for the purpose of analyzing the quarterly earnings announcement effects on the security prices of the firms. A sign test has also been used along with the event study. Findings – The study r

Prompt: Build and evaluate 'Effect of quarterly earnings announcement under different market conditions' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
