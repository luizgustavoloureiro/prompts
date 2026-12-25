# PD - cryptocurrency-returns-investor-attention-market-conditions (2025)

Paper: https://doi.org/10.4038/ijcbr.v4i1.32

Paper claim (abstract/summary, unproven until replicated): The purpose of this research is to explore how investor attention, measured by GSVI, influences cryptocurrency market behavior under varying conditions. For this the study examines the impact of Google Search Volume Index (GSVI) on cryptocurrency returns, considering market uncertainty, news sentiment, and the COVID-19 pandemic. A regression analysis was conducted using datasets covering BNB, Bitcoin, Dogecoin, Solana, and Tether from 2015 to 2022. Stata was used to estimate the relationships between cryptocurrency returns and key variables, ensuring accurate and reliable results to quantify the relationships. Our findings indicate that abnormal increases in GSVI positively affect cryptocurrency returns, particularly during high uncertainty periods and when news sentiment is favorable. Moreover, the effect of investor attention on returns was significantly amplified during the COVID-19 p

Prompt: Build and evaluate 'Cryptocurrency Returns, Investor Attention and Market Conditions' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
