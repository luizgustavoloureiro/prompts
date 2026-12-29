# PD - social-media-sentiment-stock-market-volatility-evidence-us (2024)

Paper: https://doi.org/10.26668/businessreview/2024.v9i10.4978

Paper claim (abstract/summary, unproven until replicated): Purpose: This study aims to investigate the effects of social media sentiment, measured by Twitter-based uncertainty index, on the stock market volatility of the US technology companies. Design/methodology/approach: Methodologically, we employ the quantile regression model. Our findings reveal that the volatility of Amazon, Apple, Google and IBM stocks are sensitive to the variations in twitter-based economic and market uncertainties (i.e., TEU and TMU indexes). Findings: We observe significant influences at both lower and upper quantiles. Thus, for both high and low volatility regimes, the information on twitter-based uncertainty indexes can be used to predict the market volatility of these leading hi-tech companies. Moreover, TEU and TMU indexes exert positive effects on the stock price implied volatility implying that the variance of these technology firms experiences an upward trend 

Prompt: Build and evaluate 'SOCIAL MEDIA SENTIMENT AND STOCK MARKET VOLATILITY: EVIDENCE FROM THE US HI-TECH COMPANIES' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
