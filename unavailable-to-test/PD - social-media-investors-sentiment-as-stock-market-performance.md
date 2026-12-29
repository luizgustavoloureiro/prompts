# PD - social-media-investors-sentiment-as-stock-market-performance (2023)

Paper: https://doi.org/10.1108/ijse-12-2022-0818

Paper claim (abstract/summary, unproven until replicated): Purpose This study examines the impact of social media investor sentiment on the stock market performance through qualitative and quantitative proxies. Design/methodology/approach The authors use a sample of daily stock performance related to S&P 500 Index for the period from December 18, 2017, to December 18, 2018. The social media investor sentiment was assessed through qualitative and quantitative proxies. For qualitative proxies, the study relies on three social media resources”: Twitter, Trump Twitter account and StockTwits. The authors proposed 3 methods to reflect investor sentiment. For quantitative proxies, the number of daily messages published from Trump Twitter account and StockTwits is considered as a signal of investor sentiment. For regression model, the study adopts the autoregressive distributed lagged to determine the relationships between the nonstationary series. Find

Prompt: Build and evaluate 'Social media investors' sentiment as stock market performance predictor' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
