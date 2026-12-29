# PD - exploring-influence-social-media-sentiment-stock-market-prices (2025)

Paper: https://doi.org/10.67069/ijs.02.2060

Paper claim (abstract/summary, unproven until replicated): The rapid expansion of social media platforms has transformed the way information and opinions are generated and disseminated, raising important questions about their influence on financial markets. This study empirically investigates the relationship between social media sentiment and stock market behavior by integrating sentiment analysis with traditional financial indicators. Using a mixed-methods experimental framework, sentiment scores extracted from social media content are synchronized with stock returns, trading volume, and volatility measures. The results demonstrate a statistically significant association between sentiment fluctuations and market dynamics, with positive sentiment linked to higher returns and negative sentiment associated with increased volatility and abnormal trading activity.Advanced econometric and deep learning models further reveal that sentiment variables 

Prompt: Build and evaluate 'Exploring the Influence of Social Media Sentiment on Stock Market Prices and Investor Decision Making' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
