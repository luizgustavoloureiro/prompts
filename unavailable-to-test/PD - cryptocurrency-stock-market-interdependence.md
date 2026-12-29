# PD - cryptocurrency-stock-market-interdependence (2022)

Paper: https://doi.org/10.5958/0973-9343.2022.00028.x

Paper claim (abstract/summary, unproven until replicated): Blockchain is used by different industries like banking, healthcare, law enforcement, IOT, online music, digital transfer, and real estate for transaction security purposes. Blockchain is becoming more sustainable day by day. The objective of this study is to determine the interdependence of major stock market indices and cryptocurrencies, offering investors a potential path for diversification. A quantitative study will investigate the interdependency of cryptocurrencies on different stock market indices. These are selected on the basis of high market capitalization. The research will be based on secondary data collection. Strong correlation between crypto and stocks has been seen in developing or emerging market nations, which have been at the forefront of crypto development and adoption. In 2020–21, for example, the correlation between returns of the MSCI emerging markets index and Bi

Prompt: Build and evaluate 'Cryptocurrency and stock market: Interdependence' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
