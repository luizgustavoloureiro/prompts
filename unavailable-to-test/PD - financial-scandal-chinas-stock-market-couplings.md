# PD - financial-scandal-chinas-stock-market-couplings (2018)

Paper: https://doi.org/10.18639/merj.2018.04.646193

Paper claim (abstract/summary, unproven until replicated): This paper examines the impact of CITIC Securities (CITICS)’ insider trading on five state-owned banks’ stock returns in China. We first conduct a structural Vector Autoregression model together with Granger causality to investigate the response of banks’ returns to that of CITICS. Next an Exponential Generalised AutoRegressive Conditional Heteroskedasticity process is employed to capture the volatilities of stock returns, and therefore investigate the response of five banks to that of CITICS. The dataset for three months after the scandal is obtained and the estimation results show some significant coupling effects do exist within stock returns of financial sector in stock market as well as within their volatilities. The core findings in this study suggest that Chinese stock prices could reflect all relevant information available from past changes in the share price as well as publicly 

Prompt: Build and evaluate 'Financial Scandal and China’s Stock Market Couplings' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
