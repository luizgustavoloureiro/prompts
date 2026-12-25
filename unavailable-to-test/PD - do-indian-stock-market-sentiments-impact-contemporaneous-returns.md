# PD - do-indian-stock-market-sentiments-impact-contemporaneous-returns (2018)

Paper: https://doi.org/10.1108/sajbs-06-2018-0064

Paper claim (abstract/summary, unproven until replicated): Purpose The purpose of this paper is to analyse the impact of Indian investor sentiments on contemporaneous stock returns of Bombay Stock Exchange, National Stock Exchange and various sectoral indices in India by developing a sentiment index. Design/methodology/approach The study uses principal component analysis to develop a sentiment index as a proxy for Indian stock market sentiments over a time frame from April 1996 to January 2017. It uses an exploratory approach to identify relevant proxies in building a sentiment index using indirect market measures and macro variables of Indian and US markets. Findings The study finds that there is a significant positive correlation between the sentiment index and stock index returns. Sectors which are more dependent on institutional fund flows show a significant impact of the change in sentiments on their respective sectoral indices. Research li

Prompt: Build and evaluate 'Do Indian stock market sentiments impact contemporaneous returns?' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
